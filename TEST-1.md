# RFC: AIRuntime GPU Pause and Resume

## Problem Statement

When an AIRuntime is stopped, the GPU is released and compute billing ends, while the CephFS persistent volume remains intact. However, deleting the pod also removes everything installed in the container's writable RootFS, including packages, binaries, configuration files, and other runtime modifications. Any in-memory application state is also lost. As a result, users must reinstall software and reconfigure their environment when the AIRuntime restarts.

Preserving the complete CPU and GPU memory state through a checkpoint is expensive, producing large **18–39 GB** archives that take significant time to capture, upload, store, and restore.

To avoid this overhead, AIRuntime pause uses a **filesystem-only snapshot** (`runsc fscheckpoint`) to capture only the container's writable RootFS layer. This preserves installed software and filesystem changes across resume without retaining CPU or GPU memory state. The GPU can be released during the pause, and compute billing can stop.

Pause and resume is an option the user enables when creating the AIRuntime. When enabled, the AIRuntime runs under gVisor (`runsc`) and its installed environment is preserved across pause and resume. When not enabled, it runs under `runc` as today, and only the persistent volume is preserved across stop and start.

## Goals

- **Opt in to pause and resume when the AIRuntime is created:** The user decides up front
  whether their environment should survive a pause, with packages, tools and settings
  ready to use on resume, or whether the existing stop and start, keeping only the persistent volume, is
  enough. In both cases memory is not preserved: running programs, CPU and GPU memory,
  and loaded models start fresh on resume.
- Reuse the existing stop and start APIs for pause and resume; no new endpoints.
- Keep stop and start behaviour unchanged for AIRuntimes without pause and resume.
- Release the GPU and stop compute billing while paused.
- Support all GPU templates with a single pause and resume flow.
- **Resume fallback:** If snapshot restoration is not possible, start a fresh pod with the PVC attached to retain the user's persistent data.

## Future Goals

- Support full CPU and GPU memory snapshot and restore for `aimodel` workloads using `LMCache` and vLLM `/sleep?level=2`.

## Non-Goals

- **Workload Cloning:** Creating a clone of a running workload while keeping the original
  workload running is not supported.
- **Snapshot Versioning:** Only one snapshot is maintained per runtime. The snapshot is
  deleted after a successful restore. Multiple snapshots and rollback are not supported.

## Design

### Overview

AIRuntime pause and resume uses the existing snapshot reconciler (`snapshotType: filesystem`)
and Checkpoint CSI driver. On **Pause**, the container's RootFS layer is captured and
uploaded to S3 before the pod is deleted. On **Resume**, the Checkpoint CSI driver pulls
that snapshot from S3 onto **any available node** with a matching GPU, so a paused
runtime is not tied to the node it originally ran on.

The architecture is structured around two components:

- **SnapshotJob CR and SnapshotJobReconciler (`sr-operator`):** The `SnapshotJob`
  is a Kubernetes Custom Resource (`snapshotjobs.sandbox.neevcloud.com`), executed on the
  GPU node by `sr-operator` (running as the `sr-agent` DaemonSet).
  On pause, it runs `runsc fscheckpoint` on `/` without capturing CPU RAM
  or GPU memory, verifies the capture is not empty, compresses it to `.tar.zst` and
  uploads it to S3. If any step fails, the workload is left running untouched.
- **Checkpoint CSI driver (`checkpoint.csi.neev.io`):** On resume, downloads the snapshot
  from S3, verifies its sha256, and provides it on the node before the container starts.

`sandbox-sr-operator` is renamed to `sr-operator` (DaemonSet `sr-agent`), as it now serves
both sandboxes and AIRuntimes. The `SnapshotJob` CRD is unchanged.

---

### Eligibility and Pre-requisites

For a runtime to support pause and resume, it must meet the following requirements:

1. **Opted in at create time:** `pauseResumeEnabled = true`.
2. **gVisor Runtime Environment (`runsc`):** The AIRuntime must run under gVisor using the
   `runsc` RuntimeClass, configured with `nvproxy` for NVIDIA GPU access and
   `overlay2 = "root:self"` so that gVisor manages the container's root filesystem.
   Because gVisor owns the root filesystem, it can capture and restore it with
   `runsc fscheckpoint`. `runc` provides no equivalent capability, so AIRuntimes running
   under `runc` continue with the existing stop and start behaviour.
3. **Supported Billing Plans:** The existing stop rules apply to pause: only On-Demand
   runtimes can be paused. GPU compute billing freezes to **$0.00** upon pause, and the GPU
   is released to the shared pool.

---

### Implementation Plan

#### Overview

On pause, the container's RootFS (installed packages, binaries and configuration) is
saved to S3 with `runsc fscheckpoint`, the pod is deleted and the GPU is released. On
resume, a new pod starts on any node with the same GPU model, the RootFS is restored on
top of the same image, and the same CephFS PVC is attached again. Only running processes
and memory start fresh.

The changes described in this section apply only to AIRuntimes created with pause and
resume enabled. AIRuntimes running under `runc` are unaffected and retain the existing stop
and start behaviour.

The CephFS PVC (`NEEV_WORKSPACE_DIR`) holds the user's files and every template's model
and package caches. It is kept across pause and never copied into the snapshot, so the
snapshot stays small.

Because models stay on CephFS, nothing is downloaded again on resume, but the model files
must be read back from CephFS when the model is loaded. Frameworks read these files one
after another over a single stream at about 55.5 MB/s, so a resumed runtime can take
longer to load its model than a cold start that downloads it. To fix this, a small background
program runs inside the runtime. When the user starts loading a
model, it reads the model's files in parallel across multiple streams instead of one by one,
increasing read throughput (**104.4–125.7 MB/s**). The files are then already in
memory when the framework needs them, and the model loads faster than in a cold start. If the
user does not load a model, the program stays idle and uses no memory.

#### Part 1: Filesystem Capture (`runsc fscheckpoint`)

`sr-operator` captures the container's RootFS with `runsc fscheckpoint`:

```bash
runsc --root /run/containerd/runsc/k8s.io fscheckpoint \
  --image-path=/var/lib/neev-checkpoint-scratch/<namespace>/<snapshot-job-name>/checkpoint \
  --path / \
  --direct \
  --leave-running \
  <container-id>
```

| Flag | Why |
|---|---|
| `--path /` | Captures the RootFS writable layer: packages, binaries, configuration. |
| `--direct` | Writes `multitar.img` with `O_DIRECT` when the scratch filesystem supports it, so the capture does not fill the container's page cache while the workload runs. |
| `--leave-running` | The workload keeps running on the GPU during the capture. If anything fails, the runtime is untouched. |

#### Part 2: Model Prefetch

**Problem.** After a resume, the model files are already on the PVC, so the model does not
have to be downloaded again. However, a large model is split into several shard files,
and frameworks read them one at a time over a single CephFS connection. This reads at only
**55.5 MB/s**, so loading a model from the PVC can take longer than a cold start that
downloads it from the internet.

**Measured improvement.** Reading the shards at the same time across parallel
streams raised the read speed from **55.5 MB/s** to **104.4–125.7 MB/s**. With the
shards read this way before loading, resume became faster than a cold start.

**Implementation.** `airuntime-operator` adds a new volume to every runtime pod that has a
PVC and keeps a small background program in that volume. The program starts with the
container. It is independent of the container runtime, so AIRuntimes running under both
`runsc` and `runc` benefit from faster model loading.

This program watches the processes running in the container: every 2 seconds it looks at
which files each process has opened. On resume, when the user tries to load a model stored
on the PVC, the framework opens the model's first file, and the program sees it. It then
finds the other files of the same model and reads all of them from the PVC into RAM across
parallel streams, so the framework finds them already in RAM and the model loads
faster. Until a model is loaded, the program reads nothing. It does not load all the
cached files into RAM at resume, because that would waste RAM if the user does not load a
model.

Step by step:

1. **Idle watcher.** The program runs in the background in every AIRuntime pod
   that has a PVC (`NEEV_WORKSPACE_DIR`). Every 2 s it checks the running processes in the
   container. While no model is loaded it reads nothing from storage and uses no memory for
   cache.
2. **Load detection.** When a process starts reading a model file stored on the PVC, the
   watcher notices it and finds all the other files that belong to the same model.
3. **Parallel stream read.** It reads the model's files from the PVC into RAM across
   **multiple parallel streams**, so the framework finds them already in memory.
4. **50% memory guard.** Before reading, the model's total size is checked against the
   pod's memory limit. A model larger than **50%** of the limit is skipped, to keep RAM
   headroom and avoid OOM kills.
---

### Pause Flow

Pause is triggered through the existing stop API (`POST .../airuntimes/{id}/stop`). A stop request
is handled according to whether pause and resume was enabled when the AIRuntime was created:

- **Pause and resume disabled (`runc`):** The existing stop behaviour applies. The pod and
  GPU claim are deleted, and the AIRuntime moves from `Stopping` to `Stopped`.
- **Pause and resume enabled (`runsc`):** The AIRuntime is paused. Its filesystem is saved
  to S3 before the pod is deleted, following the steps below.

1. **User Request & Validation:**
   The customer calls `/stop`. `airuntime-service` checks permissions and the existing stop
   rules (on-demand plan, `Running` phase). Because `pauseResumeEnabled = true`, it creates
   a snapshot record with status `pending` in the database, and transitions runtime phase to
   `Stopping`.
2. **Spec Patch via Kubernetes API Server:**
   `airuntime-service` patches `spec.stopped = true` on the `AIRuntime` Custom Resource
   (CR) in the **Kubernetes API Server**, returning `202 Stopping` to the user.
3. **SnapshotJob Creation (`airuntime-operator`):**
   `airuntime-operator` watches the `AIRuntime` CR. Upon detecting `spec.stopped = true`
   on a CR with `spec.pauseResumeEnabled = true`, it creates the `SnapshotJob` CR in the
   **Kubernetes API Server** instead of deleting the pod straight away:
   ```yaml
   apiVersion: sandbox.neevcloud.com/v1alpha1
   kind: SnapshotJob
   metadata:
     name: <snapshot-job-name>
     namespace: <org-project-namespace>
   spec:
     sandboxRef: <runtime-pod>
     mode: snapshot
     snapshotType: filesystem
     sandboxID: <sandbox-id>
   ```
4. **Filesystem Capture (`runsc fscheckpoint`):**
   `sr-operator` (`sr-agent`) watches the API server, claims the
   `SnapshotJob` on its worker node, and captures `/` to the node's
   scratch directory. It does not capture CPU RAM or GPU memory, and the workload keeps
   running on the GPU during the capture:
   ```bash
   runsc --root /run/containerd/runsc/k8s.io fscheckpoint \
     --image-path=/var/lib/neev-checkpoint-scratch/<namespace>/<snapshot-job-name>/checkpoint \
     --path / \
     --direct \
     --leave-running \
     <container-id>
   ```
5. **Verify the Capture:**
   `runsc fscheckpoint` can exit cleanly and capture nothing. The reconciler checks that
   the archive holds at least one file, and otherwise fails the job with `empty_capture`.
6. **Upload to S3 & SnapshotJob Ready:**
   Compresses the capture with `zstd` to `.tar.zst` and uploads it to S3 bucket
   `airuntime-snapshots`. Updates the `SnapshotJob` to `Ready`
   with `storageURI`, size, and `sha256`.
7. **Pod Deletion, Database Record & Teardown:**
   - `airuntime-operator` sees `SnapshotJob` `Ready`, deletes the pod and GPU claim to
     release the physical GPU, and updates the `AIRuntime` phase to `Stopped`. Compute
     billing stops ($0.00).
   - `airuntime-service` sees `Stopped` phase, saves the S3 URI, size, and sha256 into the
     snapshot record in `airuntime_snapshots`, and sets its status to `ready`.

#### Pause Enabled (`pauseResumeEnabled = true`, `runsc`)

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 60, "rankSpacing": 90, "padding": 20}}}%%
flowchart LR
    U["Customer"]

    subgraph CP["Control Plane (CP)"]
        direction TB
        AS["airuntime-service"]
        DB[("airuntime-service DB")]
    end

    subgraph DP["Data Plane (DP - Regional Kubernetes Cluster)"]
        direction LR
        subgraph API["Kubernetes API server"]
            direction TB
            CR["AIRuntime CR<br/>(pauseResumeEnabled = true)"]
            SJ["SnapshotJob CR<br/>(snapshotType: filesystem)"]
        end

        AO["airuntime-operator"]

        subgraph Node["GPU Node"]
            direction TB
            AG["sr-operator"]
            C7["runsc fscheckpoint<br/>(RootFS to node disk,<br/>workload keeps running)"]
            C8["verify capture is not empty"]
            AG -->|"7"| C7
            C7 -->|"8"| C8
        end
    end

    S3[("S3 Object Storage<br/>airuntime-snapshots bucket")]

    U -->|"1. POST /stop (pause request)"| AS
    AS -->|"2. validate Running,<br/>create snapshot record,<br/>phase Stopping"| DB
    AS -->|"3. patch spec.stopped = true<br/>(returns 202 Stopping)"| CR
    CR -->|"4. operator watches,<br/>sees spec.stopped"| AO
    AO -->|"5. create SnapshotJob<br/>(stored in API server)"| SJ
    SJ -->|"6. agent watches,<br/>claims job for its node"| AG
    C8 -->|"9. zstd + upload"| S3
    AG -->|"10. update SnapshotJob Ready<br/>(URI, size, sha256)"| SJ
    SJ -->|"11. operator sees Ready"| AO
    AO -->|"12. delete pod + GPU claim,<br/>phase Stopped"| CR
    CR -->|"13. status sync: Stopped"| AS
    AS -->|"14. mark snapshot ready,<br/>stop compute billing"| DB
```

#### Pause Disabled (`pauseResumeEnabled = false`, `runc`)

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 60, "rankSpacing": 90, "padding": 20}}}%%
flowchart LR
    U["Customer"]

    subgraph CP["Control Plane (CP)"]
        direction TB
        AS["airuntime-service"]
        DB[("airuntime-service DB")]
    end

    subgraph DP["Data Plane (DP - Regional Kubernetes Cluster)"]
        direction LR
        subgraph API["Kubernetes API server"]
            CR["AIRuntime CR<br/>(pauseResumeEnabled = false)"]
        end

        AO["airuntime-operator"]

        subgraph Node["GPU Node"]
            P["Source Pod (runc) + GPU Claim<br/>(deleted directly; PVC kept,<br/>RootFS discarded)"]
        end
    end

    U -->|"1. POST /stop (plain stop)"| AS
    AS -->|"2. validate Running,<br/>phase Stopping<br/>(no snapshot record)"| DB
    AS -->|"3. patch spec.stopped = true<br/>(returns 202 Stopping)"| CR
    CR -->|"4. operator watches,<br/>sees spec.stopped"| AO
    AO -->|"5. delete pod + GPU claim<br/>(no SnapshotJob)"| P
    AO -->|"6. update phase Stopped"| CR
    CR -->|"7. status sync: Stopped"| AS
    AS -->|"8. stop compute billing"| DB
```

#### Pause States and Failure Handling

- **Request rejected:** If the pause request is invalid (for example, the runtime is not `Running` or is on a reserved plan), the API immediately returns an error and the runtime continues running with no snapshot or state change.
- **Snapshot fails after acceptance:** Because the capture runs with `--leave-running`, the workload stays active on the GPU during capture and upload. If either step fails, any partial snapshot files are deleted and the runtime returns to `Running` on the same GPU so the user can try pausing again.

##### State Diagram: Pause Request Validation


```mermaid
stateDiagram-v2
    direction LR

    state "1. Running" as S1
    S1 : Status shown - Running

    state "2. Validating Request" as S2
    S2 : When - POST /stop is received
    S2 : Status shown - Running

    state "2a. Rejected - unauthorized" as R1
    R1 : When - caller is not authenticated or not authorized
    R1 : Sent to user - 401 unauthorized in the response
    R1 : Status shown - Running, unchanged

    state "2b. Rejected - not_found" as R2
    R2 : When - AIRuntime does not exist in the project
    R2 : Sent to user - 404 not_found in the response
    R2 : Status shown - Running, unchanged

    state "2c. Rejected - invalid_status" as R3
    R3 : When - AIRuntime is not Running
    R3 : Sent to user - 400 invalid_status in the response
    R3 : Status shown - current status, unchanged

    state "2d. Rejected - invalid_request" as R4
    R4 : When - AIRuntime is on a reserved plan
    R4 : Sent to user - 400 invalid_request in the response
    R4 : Status shown - Running, unchanged

    state "2e. Rejected - internal_server_error" as R5
    R5 : When - snapshot record or CR cannot be written
    R5 : Sent to user - 500 internal_server_error in the response
    R5 : Status shown - Running, unchanged

    state "3. Accepted" as S3
    S3 : When - all checks pass
    S3 : Snapshot record created as pending
    S3 : Sent to user - 202 with status Stopping
    S3 : Compute billing continues
    S3 : Status shown - Stopping

    [*] --> S1
    S1 --> S2 : user sends POST /stop
    S2 --> R1
    S2 --> R2
    S2 --> R3
    S2 --> R4
    S2 --> R5
    S2 --> S3
    R1 --> S1 : no change made
    R2 --> S1 : no change made
    R3 --> S1 : no change made
    R4 --> S1 : no change made
    R5 --> S1 : no change made
    S3 --> [*] : continues in the pause execution diagram
```

##### State Diagram: Pause Execution and Failure Notification

States 1 to 6 are the pause itself. E1 to E4 are the four ways it can fail; each failure
then passes through states 7 to 11, which revert the AIRuntime to `Running`, show the
message, and email the user. Compute billing continues from state 1 until state 6; a failed
pause never stops it, because the workload keeps running.

```mermaid
stateDiagram-v2
    direction LR

    state "1. Snapshot Requested" as S4
    S4 : When - pause request accepted
    S4 : SnapshotJob created for the pod, deadline 10 minutes
    S4 : Status shown - Stopping

    state "2. Capturing Filesystem" as S5
    S5 : When - sr-agent claims the SnapshotJob
    S5 : runsc fscheckpoint runs, workload keeps running
    S5 : Status shown - Stopping

    state "3. Verifying Capture" as S6
    S6 : When - runsc fscheckpoint exits successfully
    S6 : Status shown - Stopping

    state "4. Uploading Snapshot" as S7
    S7 : When - capture holds at least one file
    S7 : Status shown - Stopping

    state "5. Releasing GPU" as S8
    S8 : When - upload complete, SnapshotJob Ready
    S8 : Pod and GPU claim deleted, retried until done
    S8 : Status shown - Stopping

    state "6. Stopped" as S9
    S9 : Snapshot record ready, compute billing stopped
    S9 : Status shown - Stopped

    state "E1. Failed - checkpoint_failed" as E1
    E1 : When - runsc fscheckpoint exits with an error (state 2)
    E1 : Message - Pause failed - the instance's files could not be saved.
    E1 : The instance is still running and compute charges continue. Try pausing again.

    state "E2. Failed - empty_capture" as E2
    E2 : When - runsc fscheckpoint succeeds but the capture holds no file (state 3)
    E2 : Message - Pause failed - the instance's files could not be saved.
    E2 : The instance is still running and compute charges continue. Try pausing again.

    state "E3. Failed - store_failed" as E3
    E3 : When - upload to S3 fails after retries (state 4)
    E3 : Message - Pause failed - the saved files could not be stored.
    E3 : The instance is still running and compute charges continue. Try pausing again.

    state "E4. Failed - timeout" as E4
    E4 : When - SnapshotJob not Ready within 10 minutes, e.g. node or agent unresponsive (states 1, 2, 4)
    E4 : Message - Pause failed - the pause did not complete in time.
    E4 : The instance is still running and compute charges continue. Try pausing again.

    state "7. Cleaning Up" as S10
    S10 : SnapshotJob marked Failed with the reason
    S10 : Partial capture removed, pod and GPU kept
    S10 : Status shown - Stopping

    state "8. Reverted to Running" as S11
    S11 : Operator sets phase Running, condition PauseFailed
    S11 : spec.stopped set back to false
    S11 : Status shown - Stopping until the next sync

    state "9. Failure Shown" as S12
    S12 : When - next airuntime-service sync, within 15 s of the SnapshotJob failing
    S12 : Snapshot record failed with the internal reason, kept until the AIRuntime is deleted
    S12 : Audit entry written with the internal reason
    S12 : Shown to user - API and console show status Running and reason = E1 to E4 message
    S12 : Console shows a warning banner with the same message

    state "10. Email Sent" as S13
    S13 : When - immediately after state 9
    S13 : Sent to user - email to organization owners, once per failed pause
    S13 : Subject - GPU AI Instance Pause Failed
    S13 : Body - name, region, and - could not be paused and is still running.
    S13 : Compute charges continue until it is paused. Reason - E1 to E4 message
    S13 : Status shown - Running with reason

    state "11. Failure Message Cleared" as S14
    S14 : When - 24 hours after the failure, or the next accepted pause, resume or delete
    S14 : reason cleared, banner removed
    S14 : Status shown - Running

    [*] --> S4
    S4 --> S5
    S5 --> S6
    S6 --> S7
    S7 --> S8
    S8 --> S9
    S9 --> [*] : pause complete

    S5 --> E1
    S6 --> E2
    S7 --> E3
    S4 --> E4
    S5 --> E4
    S7 --> E4

    E1 --> S10
    E2 --> S10
    E3 --> S10
    E4 --> S10
    S10 --> S11
    S11 --> S12
    S12 --> S13
    S13 --> S14
    S13 --> S4 : user retries, POST /stop accepted, reason cleared
    S14 --> [*]
```

##### Pause Failure Sequence

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 60, "rankSpacing": 90, "padding": 20}}}%%
flowchart LR
    U["Customer"]

    subgraph CP["Control Plane (CP)"]
        direction TB
        AS["airuntime-service"]
        DB[("airuntime-service DB")]
    end

    subgraph DP["Data Plane (DP - Regional Kubernetes Cluster)"]
        direction LR
        subgraph API["Kubernetes API server"]
            direction TB
            CR["AIRuntime CR"]
            SJ["SnapshotJob CR"]
        end

        AO["airuntime-operator"]

        subgraph Node["GPU Node"]
            direction TB
            AG["sr-operator"]
            C5["fscheckpoint or upload fails"]
            C6["partial capture removed,<br/>workload untouched"]
            AG -->|"7"| C5
            C5 -->|"8"| C6
        end
    end

    U -->|"1. POST /stop (pause request)"| AS
    AS -->|"2. validate Running,<br/>create snapshot record,<br/>phase Stopping"| DB
    AS -->|"3. patch spec.stopped = true<br/>(returns 202 Stopping)"| CR
    CR -->|"4. operator watches,<br/>sees spec.stopped"| AO
    AO -->|"5. create SnapshotJob<br/>(stored in API server)"| SJ
    SJ -->|"6. agent watches,<br/>claims job for its node"| AG
    AG -->|"9. update SnapshotJob Failed<br/>(checkpoint_failed, empty_capture,<br/>store_failed or timeout)"| SJ
    SJ -->|"10. operator sees Failed"| AO
    AO -->|"11. phase Running + PauseFailed,<br/>pod and GPU kept"| CR
    CR -->|"12. status sync: Running"| AS
    AS -->|"13. patch spec.stopped = false"| CR
    AS -->|"14. mark snapshot record failed<br/>(failure_reason)"| DB
    AS -->|"15. email organization owners<br/>(Pause Failed, reason)"| U
```

---

### Resume Flow

Resume is triggered through the existing start API (`POST .../airuntimes/{id}/start`). A start
request is handled according to whether pause and resume was enabled when the AIRuntime was
created:

- **Pause and resume disabled (`runc`):** The existing start behaviour applies. A new pod
  is created with the persistent volume attached.
- **Pause and resume enabled (`runsc`):** The AIRuntime is resumed. Its filesystem is
  restored from S3 and the persistent volume is attached, following the steps below. If no
  snapshot is available (for example, after the AIRuntime was killed), a new pod is created
  with the persistent volume attached.

1. **User Request & Data Lookup (`airuntime-service`):**
   - **From API request:** User calls `POST /start` with `org_id`, `project_id`, and `airuntime_id` in the path (nothing in request body).
   - **From `airuntimes` table:** Checks permissions and the existing start rules (`Stopped` or `Killed`), then reads `region`, `plan_id`, `gpu_config_id`, `gpu_count`, `template_id`, `persistent_volume_name`, and `pause_resume_enabled`.
   - **From `airuntime_snapshots` table** (only when `pause_resume_enabled = true`): Reads the `ready` snapshot row for `airuntime_id` to get `id` (`snapshot_id`), `storage_uri`, `sha256`, `size_bytes`, and `snapshot_type`.

2. **Billing & GPU Reservation (`airuntime-service`):**
   Unchanged from today's start: validates the active plan and funds with `billing-service`,
   reserves GPUs with `inventory-service`, then marks the runtime `Pending` in DB.

3. **Spec Patch on Existing CR (`airuntime-service`):**
   - Reads the existing `AIRuntime` CR in Kubernetes (it already holds `spec.image`, `spec.command`, `spec.env`, `spec.apps`, `spec.storage`, `spec.compute`, and `spec.pauseResumeEnabled` from before pause).
   - Patches `spec.stopped = false` and, when a `ready` snapshot exists, `spec.restore` (`snapshotId`, `storageUri`, `sha256`), then returns `202 Pending`:

   ```yaml
   apiVersion: ai.neevcloud.com/v1alpha1
   kind: AIRuntime
   metadata:
     name: <runtime-name>
     namespace: <org-project-namespace>
   spec:
     pauseResumeEnabled: true
     stopped: false
     restore:
       snapshotId: <snapshot_id>
       storageUri: s3://airuntime-snapshots/<namespace>/<runtime_id>/<snapshot_id>.tar.zst
       sha256: <recorded-sha256>
   ```

4. **Pod Creation (`airuntime-operator`):**
   - Watches `AIRuntime` CR and sees `spec.restore` set.
   - Rebuilds the pod using `spec.image`, compute, env, ports, and PVC from the existing `AIRuntime` CR, with `runtimeClassName: runsc-root-self`.
   - Adds `dev.gvisor.internal.restore.fs-image-path`, `ckpt-gate` (`objectRef`, `sha256` from `spec.restore`):

   ```yaml
   metadata:
     annotations:
       dev.gvisor.internal.restore.fs-image-path: /var/lib/neev-checkpoint-scratch/<namespace>/<snapshot-job-name>/checkpoint
   spec:
     runtimeClassName: runsc-root-self
     nodeName: <target-gpu-node>
     volumes:
     - name: ckpt-gate
       csi:
         driver: checkpoint.csi.neev.io
         volumeAttributes:
           objectRef: s3://airuntime-snapshots/<namespace>/<runtime_id>/<snapshot_id>.tar.zst
           sha256: <recorded-sha256>
   ```

5. **Scheduling (`airuntime-reconciler`):**
   Schedules the restore pod onto the reserved GPU node (`nodeName`). Phase moves to `Deploying`.

6. **CSI Snapshot Download:**
   Before the container starts, `checkpoint.csi.neev.io` on that node downloads the `.tar.zst` file from S3 to `/var/lib/neev-checkpoint-scratch/<namespace>/<snapshot-job-name>/checkpoint/` and verifies its `sha256`.

7. **Container Restore & Startup (`runsc`):**
   - `runsc` restores RootFS from `fs-image-path`, attaches the CephFS PVC, and starts the container fresh with `model-prefetch` in the background.
   - Once `Ready`, phase moves to `Running`, compute billing restarts, and the S3 snapshot and DB record are deleted.

8. **Model Reload (`model-prefetch`):**
   - When a model loads from the PVC, `model-prefetch` reads the remaining files across parallel streams into RAM (skipped if model size exceeds 50% of pod memory).
   - Otherwise, it stays idle with zero memory or storage usage.

#### Resume Flow Diagram

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 60, "rankSpacing": 90, "padding": 20}}}%%
flowchart LR
    U["Customer"]

    subgraph CP["Control Plane (CP)"]
        direction TB
        AS["airuntime-service"]
        DB[("airuntime-service DB")]
        INV["inventory-service"]
    end

    subgraph DP["Data Plane (DP - Regional Kubernetes Cluster)"]
        direction LR
        subgraph API["Kubernetes API server"]
            direction TB
            CR["AIRuntime CR<br/>(pauseResumeEnabled = true)"]
            RP["Restore pod (runsc)"]
        end

        AO["airuntime-operator"]

        subgraph Node["Target GPU Node"]
            direction TB
            KL["Restore pod bound to this node<br/>(kubelet prepares volumes,<br/>container not started yet)"]
            subgraph CSIPOD["Checkpoint CSI driver<br/>(DaemonSet pod running on this node)"]
                CSI["download snapshot from S3,<br/>verify sha256"]
            end
            R10["gVisor restores filesystem<br/>(fs-image-path)"]
            R11["Container starts from entrypoint<br/>(fresh processes, fresh GPU context,<br/>CephFS PVC attached)"]
            KL -->|"8. before container start,<br/>kubelet calls CSI driver"| CSI
            CSI -->|"10. snapshot ready,<br/>container can start"| R10
            R10 -->|"11"| R11
        end
    end

    S3[("S3 Object Storage<br/>airuntime-snapshots bucket")]

    U -->|"1. POST /start (resume request)"| AS
    AS -->|"2. verify Stopped, load GPU config<br/>+ snapshot URI & sha256"| DB
    AS -->|"3. reserve matching GPU"| INV
    AS -->|"4. patch AIRuntime CR:<br/>stopped = false, spec.restore<br/>(returns 202 Pending)"| CR
    CR -->|"5. operator watches,<br/>sees spec.restore"| AO
    AO -->|"6. create restore pod from CR<br/>(runsc, GPU claim, PVC,<br/>fs-image-path, ckpt-gate)"| RP
    RP -->|"7. pod bound to<br/>target GPU node"| KL
    S3 -->|"9. download snapshot"| CSI
    R11 -->|"12. pod Ready"| AO
    AO -->|"13. phase Running"| CR
    CR -->|"14. status sync: Running,<br/>resume compute billing"| AS
    AS -->|"15. delete snapshot from S3"| S3
    AS -->|"16. delete snapshot record"| DB
```

#### Resume Fallback

- If a snapshot is missing, mismatched, or fails to restore, resume creates a fresh `runsc` pod with the PVC attached, the same result as a `runc` start.
- The fallback reason is recorded in the `AIRuntime` status and events, and the snapshot record's `failure_reason` is set to `resume_failed`.

---

# AIRuntime Pause and Resume APIs

No new endpoints. Pause and resume reuse the existing lifecycle APIs:

| Operation | Method | Endpoint | Change |
|---|---|---|---|
| Create | `POST` | `/api/v1beta1/orgs/{org_id}/projects/{project_id}/airuntimes` | New optional `pauseResumeEnabled` request field (default `false`). |
| Get / List | `GET` | `/api/v1beta1/orgs/{org_id}/projects/{project_id}/airuntimes[/{airuntime_id}]` | `pauseResumeEnabled` returned in the response. |
| Pause (Stop) | `POST` | `/api/v1beta1/orgs/{org_id}/projects/{project_id}/airuntimes/{airuntime_id}/stop` | No request or response change. Pauses (snapshot, then delete pod) when `pauseResumeEnabled = true`; otherwise the existing stop behaviour applies. |
| Resume (Start) | `POST` | `/api/v1beta1/orgs/{org_id}/projects/{project_id}/airuntimes/{airuntime_id}/start` | No request or response change. Resumes from the snapshot when `pauseResumeEnabled = true`; otherwise the existing start behaviour applies. |

The stop and start descriptions in `openapi.yaml` are updated to say that they pause and
resume an AIRuntime with `pauseResumeEnabled = true`. The existing statuses are used: pause
moves the AIRuntime from `Stopping` to `Stopped`, and resume moves it from `Pending` and
`Deploying` to `Running`. No new statuses are added.

## 1. Create AIRuntime

Pause and resume is enabled per AIRuntime when it is created, through a new optional field
on the existing create API. No other create parameters change.

**Endpoint**

```http
POST /api/v1beta1/orgs/{org_id}/projects/{project_id}/airuntimes
```

**New Request Field**

| Field | Type | Required | Default | Description |
|---|---|---|---|---|
| `pauseResumeEnabled` | boolean | No | `false` | Enables pause and resume for the AIRuntime. When `true`, installed packages, tools and settings are preserved across pause and resume. When `false`, stop and start preserve only the persistent volume. Memory is not preserved in either case. Cannot be changed after creation. |

**Behaviour**

| `pauseResumeEnabled` | Container runtime | Stop endpoint | Start endpoint |
|---|---|---|---|
| `true` | gVisor (`runsc`) | Pauses the AIRuntime: the filesystem is saved, then the GPU is released. | Resumes the AIRuntime: the filesystem is restored and the persistent volume is attached. |
| `false` | `runc` | Stops the AIRuntime, as today. | Starts the AIRuntime, as today, with the persistent volume attached. |

- The value is stored with the AIRuntime and returned in every AIRuntime response.
- AIRuntimes with pause and resume enabled are placed only on GPU nodes that support gVisor.
- The value is immutable: an existing AIRuntime cannot switch between `runsc` and `runc`.

**Request**

```json
{
  "name": "my-vllm-runtime",
  "region": "as-south-1",
  "templateID": "tpl-vllm",
  "gpuConfigID": "gpu-cfg-rtx5090-32gb",
  "gpuCount": 1,
  "planId": "gpu-rtx5090-on-demand",
  "storage": { "...": "..." },
  "pauseResumeEnabled": true
}
```

**Response `(201 Created)`**

Unchanged, with the new field included:

```json
{
  "id": "a1b2c3d4-e5f6-7a8b-9c0d-1e2f3a4b5c6d",
  "name": "my-vllm-runtime",
  "region": "as-south-1",
  "templateID": "tpl-vllm",
  "gpuConfigID": "gpu-cfg-rtx5090-32gb",
  "planId": "gpu-rtx5090-on-demand",
  "gpuCount": 1,
  "pauseResumeEnabled": true,
  "status": "Pending",
  ...
}
```

**Error Responses (new)**

| HTTP Status | Error Code | Description |
|---|---|---|
| `400` | `pause_resume_not_supported` | `pauseResumeEnabled` is `true`, but no GPU node in the region supports pause and resume for the requested GPU. |

Existing create errors are unchanged.

## 2. Pause AIRuntime (`/stop`)

```http
POST /api/v1beta1/orgs/{org_id}/projects/{project_id}/airuntimes/{airuntime_id}/stop
```

**Immediate Response `(202 Accepted)`**

Unchanged. The filesystem snapshot runs in the background:

```json
{
  "id": "a1b2c3d4-e5f6-7a8b-9c0d-1e2f3a4b5c6d",
  "name": "my-vllm-runtime",
  "region": "as-south-1",
  "project": "prj-7f3k2m9q",
  "templateID": "tpl-vllm",
  "templateName": "vLLM Inference Server",
  "gpuConfigID": "gpu-cfg-rtx5090-32gb",
  "planId": "gpu-rtx5090-on-demand",
  "gpuCount": 1,
  "pauseResumeEnabled": true,
  "status": "Stopping",
  "reason": null,
  ...
}
```

**Once Pause Completes (GET .../airuntimes/{id} -> 200 OK)**

After the filesystem snapshot is uploaded to S3, the pod is deleted and the GPU is freed:

```json
{
  "id": "a1b2c3d4-e5f6-7a8b-9c0d-1e2f3a4b5c6d",
  "name": "my-vllm-runtime",
  "pauseResumeEnabled": true,
  "status": "Stopped",
  "reason": null,
  ...
}
```

If the pause fails, the runtime stays on its GPU:

```json
{
  "id": "a1b2c3d4-e5f6-7a8b-9c0d-1e2f3a4b5c6d",
  "name": "my-vllm-runtime",
  "pauseResumeEnabled": true,
  "status": "Running",
  "reason": "PauseFailed",
  ...
}
```

Error responses are those of today's stop API.

## 3. Resume AIRuntime (`/start`)

```http
POST /api/v1beta1/orgs/{org_id}/projects/{project_id}/airuntimes/{airuntime_id}/start
```

**Immediate Response `(202 Accepted)`**

Unchanged. Returned after a GPU is reserved and the `AIRuntime` CR is patched:

```json
{
  "id": "a1b2c3d4-e5f6-7a8b-9c0d-1e2f3a4b5c6d",
  "name": "my-vllm-runtime",
  "pauseResumeEnabled": true,
  "status": "Pending",
  "reason": null,
  ...
}
```

**Once Resume Completes `(GET .../airuntimes/{id} -> 200 OK)`**

After the filesystem is restored, the container starts on the new GPU and passes its readiness check:

```json
{
  "id": "a1b2c3d4-e5f6-7a8b-9c0d-1e2f3a4b5c6d",
  "name": "my-vllm-runtime",
  "region": "as-south-1",
  "project": "prj-7f3k2m9q",
  "templateID": "tpl-vllm",
  "templateName": "vLLM Inference Server",
  "gpuConfigID": "gpu-cfg-rtx5090-32gb",
  "planId": "gpu-rtx5090-on-demand",
  "gpuCount": 1,
  "pauseResumeEnabled": true,
  "status": "Running",
  "reason": null,
  "ports": [
    {
      "port": 8000,
      "protocol": "TCP",
      "exposureType": "Public"
    }
  ],
  "storage": {
    "type": "persistent-network",
    "capacityGb": 100,
    "volumeId": "vol-cephfs-7f3k2m9q"
  },
  "ipAddress": "10.244.3.42",
  "uiAccess": {
    "url": "https://my-vllm-runtime.prj-7f3k2m9q.neevcloud.ai"
  },
  "sshAccess": {
    "host": "ssh.as-south-1.neevcloud.ai",
    "port": 30255,
    "username": "root"
  },
  "createdAt": "2026-11-20T10:30:00Z",
  "updatedAt": "2026-11-30T08:55:28Z"
}
```

Error responses are those of today's start API.

---

### Database Schema

**`airuntimes`:** one new column records whether pause and resume was enabled at create time:

```sql
ALTER TABLE airuntimes
    ADD COLUMN pause_resume_enabled BOOLEAN NOT NULL DEFAULT false;
```

Existing runtimes get `false` and keep today's `runc` stop and start behaviour.

**`airuntime_snapshots`:** snapshot records are tracked here. One record is created for
every pause attempt; runtimes without pause and resume (`runc`) never create one:

```sql
CREATE TABLE airuntime_snapshots (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    airuntime_id UUID NOT NULL REFERENCES airuntimes(id) ON DELETE CASCADE,
    name VARCHAR(255) NOT NULL,
    snapshot_type VARCHAR(16) NOT NULL DEFAULT 'filesystem', -- filesystem (future: memory/full)
    status VARCHAR(16) NOT NULL,          -- pending, ready, failed
    failure_reason VARCHAR(64),           -- checkpoint_failed, empty_capture, store_failed, timeout, resume_failed
    storage_uri TEXT,                     -- set when ready
    size_bytes BIGINT,                    -- set when ready
    sha256 TEXT,                          -- set when ready
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_airuntime_snapshots_airuntime_id ON airuntime_snapshots(airuntime_id);
```

Both changes go in one schema migration named by the service's current convention
(`vX.Y.Z_NN_schema.up.sql` / `.down.sql`).

- **Snapshot type:** records whether the snapshot is `filesystem` (used in v1) or a future full CPU/GPU memory snapshot, so resume restores it with the matching mode.
- **Status:** a record is created `pending` when the pause is accepted. It becomes `ready` when the snapshot is uploaded, with `storage_uri`, `size_bytes`, and `sha256` filled in, or `failed` when the pause fails, with only `failure_reason` set. These columns are nullable because a failed attempt has no snapshot.
- **Failure reason:** the reason a pause failed is stored only here, in `failure_reason`. The runtime carries only the `PauseFailed` reason.

**Example: how one snapshot record is filled** (values are illustrative)

| Request / event | id | airuntime_id | name | snapshot_type | status | failure_reason | storage_uri | size_bytes | sha256 | created_at | updated_at |
|---|---|---|---|---|---|---|---|---|---|---|---|
| `POST /stop` (pause) accepted | `9f1c...` | `a1b2...` | `snap-my-vllm-runtime-pause` | `filesystem` | `pending` | `NULL` | `NULL` | `NULL` | `NULL` | `10:00:00` | `10:00:00` |
| Pause succeeded | `9f1c...` | `a1b2...` | `snap-my-vllm-runtime-pause` | `filesystem` | `ready` | `NULL` | `s3://airuntime-snapshots/.../sj-9f1c.tar.zst` | 45.59 MB | `3a7bd3e2...` | `10:00:00` | `10:00:15` |
| Pause failed (upload) | `9f1c...` | `a1b2...` | `snap-my-vllm-runtime-pause` | `filesystem` | `failed` | `store_failed` | `NULL` | `NULL` | `NULL` | `10:00:00` | `10:00:15` |
| Resume failed | `9f1c...` | `a1b2...` | `snap-my-vllm-runtime-pause` | `filesystem` | `ready` | `resume_failed` | `s3://airuntime-snapshots/.../sj-9f1c.tar.zst` | 45.59 MB | `3a7bd3e2...` | `10:00:00` | `12:05:00` |
| Resume succeeded | record deleted | | | | | | | | | | |

A pause ends as either `ready` or `failed`, never both. A `ready` record is deleted only after a successful resume.
- **Automatic Cleanup (`ON DELETE CASCADE`):** If the customer deletes the AIRuntime, all associated snapshots are automatically pruned.

---

### Billing

Billing follows today's stop and start events, plus snapshot storage while a runtime is paused:

**GPU Compute Billing Freezes on Pause:**
- `runc`: the existing stop billing applies.
- Pause (`runsc`): as soon as the `SnapshotJob` completes and the pod is deleted, `airuntime-service` sends the existing stop lifecycle event to `billing-service`. The GPU compute charge drops to **$0.00**.

**Snapshot Storage Billed Without Grace Period (paused runtimes only):**
- Once uploaded, snapshot size (`capacity_gb`) is sent to `billing-service` (`product_id: "storage"`, `storage_type: "snapshot"`, `lifecycle_action: "create"`).
- Storage is billed hourly for as long as the snapshot exists.
- The CephFS PVC keeps being billed at its own network-storage rate while the runtime is paused, as it is today for a stopped runtime.

**Billing when Pause Fails:**
- The runtime remains in `Running` status; normal compute billing continues unchanged since the workload was not interrupted.

**Billing on Resume:**
- Compute charges resume once the new pod is Ready. The snapshot is deleted from S3, terminating snapshot storage charges.

---

### Infrastructure Changes

The infrastructure requirements needed on GPU nodes running pausable runtimes
(`runc` nodes need no change):

1. **Configure `runsc` (`runsc-root-self` RuntimeClass) with:**
   - `nvproxy = "true"`
   - `overlay2 = "root:self"`
2. **GPU Device Bind Mount:**
   - The GPU Operator creates the GPU device files under `/run/nvidia/driver/dev`, but `runsc` looks for them in host `/dev`. Bind-mount `/run/nvidia/driver/dev/nvidia*` to host `/dev/nvidia*` on each GPU node so the sandbox can access the GPU.
3. **Operator rename:** `sr-operator` replaces `sandbox-sr-operator`.

---

### Security and Tenancy

- **Encryption:** Snapshots are encrypted at rest (S3 SSE) and in transit (TLS).
- **Integrity:** The CSI driver verifies the snapshot's sha256 before the container starts.
- **Tenant Isolation:** Snapshots are strictly scoped to their organization, project, and region.
- **Access Control:** Only authenticated, authorized users with access to the runtime can pause or resume it.
- **Audit Logging:** Every lifecycle transition is recorded in the platform audit log.

---

### Trade-offs

- **Opt-in, chosen at create time:** gVisor adds syscall overhead and some software does not
  run under it, so pause and resume is not forced on every runtime. Users who do not enable
  it keep `runc` and today's stop and start behaviour. The choice cannot be changed later.
- **In-memory state is not preserved:** Running processes, loaded model weights in VRAM,
  KV cache, and in-progress training steps are not saved. On resume, workloads restart from
  their entrypoint with RootFS packages, configs, and PVC data intact, and resume training
  from checkpoints written to the persistent volume.
- **Pause takes longer than a stop:** the capture and upload run
  before the pod is deleted.


### Rejected Approaches

| Rejected Approach | Why It Was Rejected |
|---|---|
| **New `/pause` and `/resume` endpoints** | - Two lifecycle pairs that both release the GPU and keep the PVC would confuse users and clients.<br/>- Whether a runtime pauses or stops is decided at create time, so the existing `/stop` and `/start` can carry pause and resume. |
| **Pause and resume (gVisor) for every runtime** | - Some workloads are slower or do not run under gVisor.<br/>- Users who do not need pause and resume should not pay that cost. |
| **Full Memory + CUDA Checkpoint (`cuda-checkpoint` + `runsc checkpoint`)** | - **Snapshot size:** produces **18–39 GB** archives (slow upload/storage) vs **46–164 MB** compressed for a filesystem snapshot.<br/>- **GPU memory cap:** practical uploads require a ~5 GB VRAM limit, excluding almost every inference server.<br/>- **Template-specific steps:** vLLM requires `/pause` + `/sleep` before capture and `/wake_up` + `/resume` on restore.<br/>- **Node/GPU coupling:** requires `cuda-checkpoint` on every node and pod, plus matching GPU model and driver on resume. |
| **vLLM & Triton Weight Offload via PVC** | - Works only for templates with an unload API.<br/>- Still needs `cuda-checkpoint` and a matching GPU and driver.<br/>- Still reloads weights on resume, which the filesystem snapshot also does, for every template. |
| **Re-downloading Models from Central S3 (`validated-models`)** | - Applies only to models from the platform library.<br/>- Same `cuda-checkpoint` and same-GPU requirements as above. |
| **CPU-Only Snapshot (skipping `cuda-checkpoint`)** | - gVisor panics (`nvproxy: object handle is not restorable`) while processes hold the GPU.<br/>- The restored process would have no GPU memory or CUDA context. |
