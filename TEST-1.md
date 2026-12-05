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
- **Resume never blocks the user:** If the snapshot cannot be restored, the AIRuntime
  still starts, fresh with its persistent volume, and the user is told why in `reason`
  and by email.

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
4. **RootFS size cap:** The RootFS of an AIRuntime with pause and resume enabled is capped
   at **10 GiB** (`ROOTFS_SNAPSHOT_LIMIT_GB`), instead of the 50 GiB
   (`ROOTFS_EPHEMERAL_LIMIT_GB`) other AIRuntimes get. Everything in the RootFS is captured
   on pause, so the cap keeps every snapshot small enough to capture, compress and upload
   within the pause timeout. Large files such as models and datasets belong on the
   persistent volume, which is not part of the snapshot.

   The cap uses the same per-pod gVisor flag as sandboxes: `airuntime-operator` sets the
   annotation `dev.gvisor.flag.overlay2: "root:self,size=<bytes>"` on the pod. A write that
   would take the RootFS past the cap fails inside the container with "no space left on
   device", as on a full disk.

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
finds the other files of the same model and reads the next ones from the PVC into RAM across
parallel streams, a few shards ahead of the framework, so the framework finds them already
in RAM and the model loads faster. Until a model is loaded, the program reads nothing. It does not load all the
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
4. Only the next shards are read into RAM, up to **8 GiB** ahead of the framework, always
   keeping **4 GiB** of memory free for it. Reading pauses when memory is low, so it never
   causes an OOM kill, and models of any size get the speed-up.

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
            C6["check RootFS size and<br/>scratch disk free space"]
            C7["runsc fscheckpoint<br/>(RootFS to node disk,<br/>workload keeps running)"]
            C8["verify capture is not empty"]
            AG -->|"7"| C6
            C6 --> C7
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

    U -->|"1. POST /stop"| AS
    AS -->|"2. validate Running,<br/>phase Stopping<br/>(no snapshot record)"| DB
    AS -->|"3. patch spec.stopped = true<br/>(returns 202 Stopping)"| CR
    CR -->|"4. operator watches,<br/>sees spec.stopped"| AO
    AO -->|"5. delete pod + GPU claim<br/>(no SnapshotJob)"| P
    AO -->|"6. update phase Stopped"| CR
    CR -->|"7. status sync: Stopped"| AS
    AS -->|"8. stop compute billing"| DB
```

#### Pause and Resume States and Failure Handling

A pause can fail in two ways, and the user is told differently in each:

- **Validation error (synchronous).** `POST /stop` is rejected before the pause starts.
  The error is returned in the response to that request, and nothing else is sent.
- **Pause failure (asynchronous).** `POST /stop` is accepted with `202`, and the snapshot
  fails later while it is being taken. The response has already been sent, so the user is
  told through the AIRuntime's `reason` field and by email.

| | Validation error (synchronous) | Pause failure (asynchronous) |
|---|---|---|
| When it occurs | While `POST /stop` is handled, before anything changes | After `202`, while the AIRuntime is `Stopping` |
| Response to `POST /stop` | `400`, `404` or `500` with `code` and `message` | `202` with `status: Stopping` |
| Where the user sees the error | Only in the response to that request | In `reason` on `GET` and `List`, and in the console |
| Error shown to the user | Error code and message, in the response | Error message, in `reason` |
| Email | Not sent | Sent to the organization owners |
| How long the error is shown | Only in that response | 1 hour from when the error is sent to the user |
| AIRuntime after the error | Unchanged status, still running | `Running` on the same GPU; the partial capture is removed |

##### Validation Errors (Synchronous)

The stop API validates the request before the AIRuntime or its CR is changed. A rejected
request returns an error instead of `202 Accepted`, in the existing error body. No pause
starts, and the response is the only place the user sees the error.

```json
{
  "code": "invalid_status",
  "message": "cannot stop a GPU Instance in status Killed"
}
```

These are the existing stop errors; pause and resume adds none.

| HTTP Status | Error Code | When it occurs | Message shown to the user |
|---|---|---|---|
| `400` | `invalid_status` | The AIRuntime is in a status that cannot be stopped, for example `Killed`, `Failed` or `Terminating`. | cannot stop a GPU Instance in status `<status>` |
| `400` | `invalid_request` | The AIRuntime is on a reserved plan. | GPU Instances on a reserved plan cannot be stopped |
| `404` | `not_found` | The AIRuntime does not exist in the project. | airuntime not found |
| `500` | `internal_server_error` | The plan check, database update or CR patch fails. | failed to stop GPU Instance |

##### Pause Failures (Asynchronous)

A pause can fail at six points after `POST /stop` is accepted. The capture runs with
`--leave-running`, so the workload is never suspended and every failure returns the
AIRuntime to `Running` on the same pod and GPU.

```mermaid
%%{init: {"themeVariables": {"fontSize": "18px"}, "flowchart": {"useMaxWidth": false, "wrappingWidth": 400, "nodeSpacing": 50, "rankSpacing": 60}}}%%
flowchart LR
    R0(["Running"]) -->|POST /stop| A["Stopping<br/>SnapshotJob created"]
    A --> K["Pre-capture checks"] --> B["Filesystem capture"] --> C["Verify capture"] --> D["Upload to S3"] --> E["Snapshot ready"] --> G["Delete pod and GPU claim"] --> H(["Stopped"])

    A -->|timeout, 10 minutes| F["Pause failed<br/>SnapshotJob Failed"]
    K -->|rootfs_too_large| F
    K -->|scratch_disk_full| F
    B -->|checkpoint_failed| F
    C -->|empty_capture| F
    D -->|store_failed| F

    F --> F1["Delete partial capture"] --> F2["Keep existing pod and GPU"] --> F3(["Running"]) --> F4["Set reason and<br/>email the user"] --> F5["Clear reason<br/>after 1 hour"]

    classDef ok fill:#e8f5e9,stroke:#2e7d32
    classDef fail fill:#fdecea,stroke:#c62828
    class H ok
    class F,F1,F2,F3,F4,F5 fail
    linkStyle 8,9,10,11,12,13 stroke:#c62828,color:#c62828
```

| Error | When it occurs | Message shown to the user |
|---|---|---|
| `rootfs_too_large` | Before the capture, `sr-agent` finds that the RootFS changes are larger than the cap (`MAX_FS_CAPTURE_BYTES`, equal to the 10 GiB RootFS cap). This can happen only to an AIRuntime created before the cap. Nothing is written to the node disk. | Pause failed: the instance's files are too large to save. Move large files to the persistent volume and try pausing again. The instance is still running and compute charges continue. |
| `scratch_disk_full` | Before the capture, `sr-agent` finds that the free space on the node's scratch disk (`/var/lib/neev-checkpoint-scratch`, read with `statfs`) is less than the RootFS size plus a reserve (`MIN_SCRATCH_FREE_BYTES`, 10 GiB). The capture is not started, so the node disk is never filled for other workloads. | Pause failed: the instance could not be paused right now. The instance is still running and compute charges continue. Try pausing again later. |
| `timeout` | The `SnapshotJob` does not reach `Ready` within 10 minutes—either because `sr-agent` on the GPU node did not pick up the job, or because capturing, compressing, or uploading the RootFS took longer than 10 minutes. `airuntime-operator` stops waiting and marks the job `Failed`. | Pause failed: the pause did not complete in time. The instance is still running and compute charges continue. Try pausing again. |
| `checkpoint_failed` | `runsc fscheckpoint` exits with an error. | Pause failed: the instance's files could not be saved. The instance is still running and compute charges continue. Try pausing again. |
| `empty_capture` | `runsc fscheckpoint` completes, but the capture holds no file. | Pause failed: the instance's files could not be saved. The instance is still running and compute charges continue. Try pausing again. |
| `store_failed` | The upload to S3 fails after its retries. | Pause failed: the saved files could not be stored. The instance is still running and compute charges continue. Try pausing again. |

For all six failures:

1. The `SnapshotJob` is marked `Failed` with the error code.
2. The partial capture is deleted.
3. The existing pod keeps running and the GPU stays allocated; compute is still charged.
4. The AIRuntime status returns to `Running`.
5. Once `airuntime-service` syncs the failure, the error message is set in `reason`, an email is sent to the user and a `GPU Pause Failed` audit entry is written (see [Audit Logging](#audit-logging)).
6. The message is cleared from `reason` after 1 hour.

The message is returned in the existing `reason` field of the AIRuntime response, so
`GET` and `List` show it with no API change, and the console reads it from there:

```json
{
  "id": "a1b2c3d4-e5f6-7a8b-9c0d-1e2f3a4b5c6d",
  "name": "my-vllm-runtime",
  "pauseResumeEnabled": true,
  "status": "Running",
  "reason": "Pause failed: the saved files could not be stored. The instance is still running and compute charges continue. Try pausing again.",
  ...
}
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
    AS -->|"15. email the user who paused<br/>(Pause Failed, reason)"| U
```

---

### Resume Flow

Resume is triggered through the existing start API (`POST .../airuntimes/{id}/start`). A start
request is handled according to whether pause and resume was enabled when the AIRuntime was
created:

- **Pause and resume disabled (`runc`):** The existing start behaviour applies. A new pod
  is created with the persistent volume attached.
- **Pause and resume enabled (`runsc`):** The steps below apply.

1. **User Request & Data Lookup (`airuntime-service`):**
   - **From API request:** User calls `POST /start` with `org_id`, `project_id`, and `airuntime_id` in the path. The request body is unchanged.
   - **From `airuntimes` table:** Checks permissions and the existing start rules (`Stopped` or `Killed`), then reads `region`, `plan_id`, `gpu_config_id`, `gpu_count`, `template_id`, `persistent_volume_name`, and `pause_resume_enabled`.
   - **From `airuntime_snapshots` table** (only when `pause_resume_enabled = true`): Reads the `ready` snapshot row for `airuntime_id` to get `id` (`snapshot_id`), `storage_uri`, `sha256`, `size_bytes`, and `snapshot_type`.
   - **Snapshot choice:** Uses the snapshot when a `ready` record exists and its `snapshot_type` is supported. Otherwise the AIRuntime starts fresh with its persistent volume (see [Resume Failures](#resume-failures)). The request is never rejected because of the snapshot.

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
   - Rebuilds the pod using `spec.image`, compute, env, ports, and PVC from the existing `AIRuntime` CR, with the snapshot's `runtime_class` as `runtimeClassName` and the container image pinned to the snapshot's `image_digest`.
   - Adds `dev.gvisor.internal.restore.fs-image-path`, `ckpt-gate` (`objectRef`, `sha256` from `spec.restore`):

   ```yaml
   metadata:
     annotations:
       dev.gvisor.internal.restore.fs-image-path: /var/lib/neev-checkpoint-scratch/<namespace>/<snapshot-job-name>/checkpoint
   spec:
     runtimeClassName: <runtime_class from the snapshot, e.g. runsc-20261109>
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
   Before the container starts, `checkpoint.csi.neev.io` on that node downloads the `.tar.zst` file from S3 to `/var/lib/neev-checkpoint-scratch/<namespace>/<snapshot-job-name>/checkpoint/` and verifies its `sha256`. If the download or the check fails, the AIRuntime starts fresh (see [Resume Failures](#resume-failures)).

7. **Container Restore & Startup (`runsc`):**
   - `runsc` restores RootFS from `fs-image-path`, attaches the CephFS PVC, and starts the container fresh with `model-prefetch` in the background.
   - Once `Ready`, phase moves to `Running`, compute billing restarts, and the S3 snapshot and DB record are deleted.
   - If `runsc` rejects the RootFS image, or the pod is not `Ready` within 10 minutes, the AIRuntime starts fresh (see [Resume Failures](#resume-failures)).

8. **Model Reload (`model-prefetch`):**
   - When a model loads from the PVC, `model-prefetch` reads the next shards across parallel streams into RAM, up to 8 GiB ahead of the framework.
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

#### Resume Failures

A resume is never rejected or stopped because of the snapshot. When the snapshot cannot be
restored, the AIRuntime starts fresh on the same reserved GPU with its persistent volume
attached, and the user is told why. This follows how sandbox resume handles a rejected
checkpoint in `aiagent-service`. Data on the persistent volume is always kept; only the
packages, tools and settings installed in the RootFS since creation are lost.

```mermaid
%%{init: {"themeVariables": {"fontSize": "18px"}, "flowchart": {"useMaxWidth": false, "wrappingWidth": 400, "nodeSpacing": 50, "rankSpacing": 60}}}%%
flowchart LR
    S0(["Stopped"]) -->|POST /start| C{"Snapshot<br/>usable?"}
    C -->|yes| P["Pending<br/>GPU reserved, 202"] --> D["Deploying<br/>download, verify sha256,<br/>restore RootFS"] --> R(["Running<br/>files restored<br/>reason: null"])
    C -->|"no ready snapshot<br/>(Killed / Preempted)"| FN["Pending to Deploying<br/>fresh runsc pod,<br/>persistent volume attached"] --> RN(["Running<br/>reason: null"])
    C -->|snapshot_unsupported| FP["Pending to Deploying<br/>fresh runsc pod,<br/>persistent volume attached"]
    D -->|"download_failed<br/>checksum_mismatch<br/>restore_failed<br/>restore_timeout"| F["Operator recreates the pod<br/>without the snapshot,<br/>same GPU, status stays Deploying"]
    FP --> RF(["Running<br/>fresh environment"])
    F --> RF
    RF --> N["Set reason and email<br/>the user who resumed"] --> N2["Clear reason<br/>after 1 hour"]

    classDef ok fill:#e8f5e9,stroke:#2e7d32
    classDef fail fill:#fdecea,stroke:#c62828
    classDef warn fill:#fff8e1,stroke:#f9a825
    class R,RN ok
    class F,FP fail
    class RF,N,N2 warn
    linkStyle 6,7 stroke:#c62828,color:#c62828
```

##### Validation Errors (Synchronous)

The start API validates the request before anything is changed. A rejected request returns
an error instead of `202 Accepted`, in the existing error body, and the resume does not start:

- The AIRuntime stays paused in `Stopped`.
- The snapshot is kept in S3, unchanged, and is used by the next `POST /start`.
- No GPU is reserved and nothing is charged.
- The error is shown only in the response; `reason` is not set and no email is sent.

The user fixes the cause, for example adds funds or waits for GPUs, and sends `POST /start`
again.

```json
{
  "code": "insufficient_resources",
  "message": "No GPUs available in the selected region"
}
```

These are the existing start errors; pause and resume adds none.

| HTTP Status | Error Code | When it occurs | Message shown to the user |
|---|---|---|---|
| `400` | `invalid_status` | The AIRuntime is not `Stopped`, `Killed` or `Preempted`, or its status changed during the request. | cannot start a GPU Instance in status `<status>` |
| `400` | `invalid_request` | The AIRuntime is on a reserved plan. | GPU Instances on a reserved plan cannot be started |
| `400` | `invalid_plan_id` | The AIRuntime's plan is no longer active. | the GPU Instance plan is no longer active |
| `400` | `insufficient_resources` | The organization does not have enough funds, or no GPU is free in the region. | Insufficient funds for the selected plan / No GPUs available in the selected region |
| `400` | `invalid_config_id` | The GPU configuration is no longer offered for GPU Instances. | The selected GPU configuration is not available for GPU Instances |
| `404` | `not_found` | The AIRuntime does not exist in the project. | airuntime not found |
| `503` | `service_unavailable` | GPU availability cannot be confirmed right now. | GPU availability is being refreshed; try again shortly |
| `500` | `internal_server_error` | The plan or funds check, database update or CR patch fails. | failed to start GPU Instance |

The snapshot is not checked here, so it never causes a validation error. Snapshot problems
are handled after `202`, as below.

##### Snapshot Unavailable (Synchronous)

When the user sends `POST /start`, `airuntime-service` first looks for a snapshot it can
restore. In the cases below there is none. The request is not rejected: it is accepted
with `202`, and the AIRuntime starts with a fresh pod and its persistent volume.

| Case | What happens | Shown to the user |
|---|---|---|
| No `ready` snapshot | The AIRuntime was `Killed` or `Preempted` without a pause, so nothing was saved. It starts fresh with its persistent volume. | Nothing; `reason` stays empty and no email is sent. |
| `snapshot_unsupported` | The record's `snapshot_type` is not supported by this release. `spec.restore` is not set and it starts fresh with its persistent volume. | Steps 6 to 8 below apply: `reason`, email and audit entry. |
| `snapshot_incompatible` | No GPU node in the region can restore the snapshot: none serves its `runsc` runtime class with a compatible driver. It starts fresh on the newest runtime class with its persistent volume. | Steps 6 to 8 below apply: `reason`, email and audit entry. |

##### Restore Failures (Asynchronous)

A restore can fail at four points after `POST /start` is accepted with `202`, all while the
AIRuntime is `Deploying`. The response has already been sent, so the user is told through
`reason` and by email. The AIRuntime is never left stopped: it starts fresh on the same GPU.

| Error | When it occurs | Detected by | Message shown to the user |
|---|---|---|---|
| `download_failed` | The S3 object is missing or cannot be downloaded to the node. Kubelet keeps retrying the mount until the restore deadline. | Checkpoint CSI driver, before the container starts | Resume could not restore the saved files: they could not be downloaded. The instance started fresh with its persistent volume. Packages, tools and settings installed outside the persistent volume need to be set up again. |
| `checksum_mismatch` | The downloaded file's `sha256` differs from the recorded `sha256`, so the file is damaged. | Checkpoint CSI driver, before the container starts | Resume could not restore the saved files: they are damaged. The instance started fresh with its persistent volume. Packages, tools and settings installed outside the persistent volume need to be set up again. |
| `restore_failed` | `runsc` rejects the RootFS image. The container waits in `StartError`, `RunContainerError` or `CrashLoopBackOff` while restoring, the same signal sandbox uses to detect a rejected restore. | `airuntime-operator`, from the pod's container status | Resume could not restore the saved files. The instance started fresh with its persistent volume. Packages, tools and settings installed outside the persistent volume need to be set up again. |
| `restore_timeout` | The restore pod is not `Ready` within 10 minutes of creation, for example when the download keeps failing. | `airuntime-operator` | Resume could not restore the saved files in time. The instance started fresh with its persistent volume. Packages, tools and settings installed outside the persistent volume need to be set up again. |

The CSI driver returns its error code in the mount error, which kubelet records as a
`FailedMount` event on the pod; `airuntime-operator` reads the code from that event.

For all four failures:

1. `airuntime-operator` detects the failure and records it on the `AIRuntime` CR:

   ```yaml
   status:
     restore:
       snapshotId: <snapshot_id>
       result: Failed
       failureReason: checksum_mismatch
   ```

2. `airuntime-operator` deletes the restore pod.
3. `airuntime-operator` creates the pod again from the same CR, on the same `nodeName` and
   GPU claim, without the `fs-image-path` annotation and the `ckpt-gate` volume. The GPU
   stays reserved and the persistent volume is attached. Because `status.restore.result` is
   `Failed` for this `snapshotId`, the restore is not tried again.
4. The status stays `Deploying` and moves to `Running` when the fresh pod is `Ready`.
   Compute billing starts at `Running`, as on a normal start, so the failed attempt is not
   charged.
5. On its next sync, `airuntime-service` sees the failure on the CR. It sets the snapshot
   record to `failed` with the error code in `failure_reason`, deletes the snapshot object
   from S3 and removes `spec.restore` from the CR. The snapshot is never restored again.
6. `airuntime-service` sets the error message in `reason` and emails the user who resumed
   (`resumed_by`).
7. `airuntime-service` writes a `GPU Restore Failed` audit entry, attributed to that user
   (see [Audit Logging](#audit-logging)).
8. The message is cleared from `reason` after 1 hour.

If the fresh pod itself fails to start, the existing start failure handling applies.

The message is returned in the existing `reason` field, so `GET` and `List` show it with no
API change, and the console reads it from there:

```json
{
  "id": "a1b2c3d4-e5f6-7a8b-9c0d-1e2f3a4b5c6d",
  "name": "my-vllm-runtime",
  "pauseResumeEnabled": true,
  "status": "Running",
  "reason": "Resume could not restore the saved files: they are damaged. The instance started fresh with its persistent volume. Packages, tools and settings installed outside the persistent volume need to be set up again.",
  ...
}
```

The error code is kept only in `airuntime_snapshots.failure_reason`, as for pause failures.

---

# AIRuntime Pause and Resume APIs

No new endpoints. Pause and resume reuse the existing lifecycle APIs:

| Operation | Method | Endpoint | Change |
|---|---|---|---|
| Create | `POST` | `/api/v1beta1/orgs/{org_id}/projects/{project_id}/airuntimes` | New optional `pauseResumeEnabled` request field (default `false`). |
| Pause (Stop) | `POST` | `/api/v1beta1/orgs/{org_id}/projects/{project_id}/airuntimes/{airuntime_id}/stop` | No request or response change. Pauses (snapshot, then delete pod) when `pauseResumeEnabled = true`; otherwise the existing stop behaviour applies. |
| Resume (Start) | `POST` | `/api/v1beta1/orgs/{org_id}/projects/{project_id}/airuntimes/{airuntime_id}/start` | No request or response change. Resumes from the snapshot when `pauseResumeEnabled = true`; otherwise the existing start behaviour applies. |

## 1. Create AIRuntime

Pause and resume is enabled per AIRuntime when it is created, through a new optional field
on the existing create API. No other create parameters change.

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
- AIRuntimes with pause and resume enabled have a 10 GiB RootFS; large files belong on the persistent volume.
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

**Error Responses**

Unchanged from today's create API.

## 2. Pause AIRuntime (`/stop`)

When `pauseResumeEnabled = true`, the existing stop API pauses the AIRuntime: the filesystem
is saved to S3, then the pod is deleted and the GPU is released. When it is `false`, the
existing stop behaviour applies.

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

**Once Pause Completes `(GET .../airuntimes/{id} -> 200 OK)`**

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

**When the Pause Fails `(GET .../airuntimes/{id} -> 200 OK)`**

The AIRuntime returns to `Running` on the same pod and GPU, and `reason` says why for 1 hour
(see [Pause Failures (Asynchronous)](#pause-failures-asynchronous)):

```json
{
  "id": "a1b2c3d4-e5f6-7a8b-9c0d-1e2f3a4b5c6d",
  "name": "my-vllm-runtime",
  "pauseResumeEnabled": true,
  "status": "Running",
  "reason": "Pause failed: the saved files could not be stored. The instance is still running and compute charges continue. Try pausing again.",
  ...
}
```

**Error Responses**

Unchanged from today's stop API (see [Validation Errors (Synchronous)](#validation-errors-synchronous)):

| HTTP Status | Error Code | Description |
|---|---|---|
| `400` | `invalid_status` | The AIRuntime is in a status that cannot be stopped. |
| `400` | `invalid_request` | The AIRuntime is on a reserved plan. |
| `404` | `not_found` | The AIRuntime does not exist in the project. |
| `500` | `internal_server_error` | The plan check, database update or CR patch fails. |

## 3. Resume AIRuntime (`/start`)

When `pauseResumeEnabled = true`, the existing start API resumes the AIRuntime: a GPU is
reserved, the filesystem is restored from S3 and the persistent volume is attached. When it
is `false`, the existing start behaviour applies.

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

After the filesystem is restored, the container starts on the new GPU and passes its
readiness check:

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
  "createdAt": "2026-11-20T10:30:00Z",
  "updatedAt": "2026-11-30T08:55:28Z"
}
```

**When the Snapshot Could Not Be Restored `(GET .../airuntimes/{id} -> 200 OK)`**

The AIRuntime is `Running` on a fresh pod with its persistent volume, and `reason` says why
for 1 hour (see [Resume Failures](#resume-failures)):

```json
{
  "id": "a1b2c3d4-e5f6-7a8b-9c0d-1e2f3a4b5c6d",
  "name": "my-vllm-runtime",
  "pauseResumeEnabled": true,
  "status": "Running",
  "reason": "Resume could not restore the saved files: they are damaged. The instance started fresh with its persistent volume. Packages, tools and settings installed outside the persistent volume need to be set up again.",
  ...
}
```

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
    requested_by UUID NOT NULL,           -- user who sent POST /stop
    resumed_by UUID,                      -- user who sent POST /start, set on resume
    name VARCHAR(255) NOT NULL,
    snapshot_type VARCHAR(16) NOT NULL DEFAULT 'filesystem', -- filesystem (future: memory/full)
    status VARCHAR(16) NOT NULL,          -- pending, ready, failed
    failure_reason VARCHAR(64),           -- pause: rootfs_too_large, scratch_disk_full, checkpoint_failed, empty_capture, store_failed, timeout; resume: snapshot_unsupported, download_failed, checksum_mismatch, restore_failed, restore_timeout, snapshot_incompatible
    storage_uri TEXT,                     -- set when ready
    size_bytes BIGINT,                    -- set when ready
    sha256 TEXT,                          -- set when ready
    runtime_class VARCHAR(64),            -- runsc RuntimeClass the snapshot was taken under, set when ready
    driver_version VARCHAR(32),           -- NVIDIA driver on the node at pause, set when ready
    image_digest TEXT,                    -- container image digest at pause, set when ready
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_airuntime_snapshots_airuntime_id ON airuntime_snapshots(airuntime_id);
```

**Example: how one snapshot record is filled** (values are illustrative)

| Request / event | id | airuntime_id | requested_by | resumed_by | name | snapshot_type | status | failure_reason | storage_uri | size_bytes | sha256 | created_at | updated_at |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `POST /stop` (pause) accepted | `9f1c...` | `a1b2...` | `5e7d...` | `NULL` | `snap-my-vllm-runtime-pause` | `filesystem` | `pending` | `NULL` | `NULL` | `NULL` | `NULL` | `10:00:00` | `10:00:00` |
| Pause succeeded | `9f1c...` | `a1b2...` | `5e7d...` | `NULL` | `snap-my-vllm-runtime-pause` | `filesystem` | `ready` | `NULL` | `s3://airuntime-snapshots/.../sj-9f1c.tar.zst` | 45.59 MB | `3a7bd3e2...` | `10:00:00` | `10:00:15` |
| Pause failed (upload) | `9f1c...` | `a1b2...` | `5e7d...` | `NULL` | `snap-my-vllm-runtime-pause` | `filesystem` | `failed` | `store_failed` | `NULL` | `NULL` | `NULL` | `10:00:00` | `10:00:15` |
| Restore failed, started fresh (S3 object deleted) | `9f1c...` | `a1b2...` | `5e7d...` | `7c2a...` | `snap-my-vllm-runtime-pause` | `filesystem` | `failed` | `checksum_mismatch` | `s3://airuntime-snapshots/.../sj-9f1c.tar.zst` | 45.59 MB | `3a7bd3e2...` | `10:00:00` | `12:05:00` |
| Resume succeeded | record deleted | | | | | | | | | | | | |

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

### Audit Logging

Pause and resume write audit entries the same way as today's stop and start: through the
audit outbox (`pkg/auditoutbox`), with `resource_type` AIRuntime and the AIRuntime's name,
region and snapshot ID in the metadata. No entry is written by hand to `audit-service`.

**How each entry is attributed:**

- **Request entries** (`POST /stop`, `POST /start`): written by the API handler when it
  accepts the request. `Enqueue` attributes the entry automatically to the caller: the
  user (with the PAT ID when one was used), or the API key.
- **Result entries** (pause done, pause failed, resume done, restore failed): written by
  `airuntime-service` when it syncs the result from the CR, after the response was sent.
  The entry sets `UserID` to the user who asked: `requested_by` for a pause and
  `resumed_by` for a resume, so the entry names that user and not the platform.

**When an entry is written:**

| Case | Event type | Description | Attributed to |
|---|---|---|---|
| `POST /stop` accepted | `GPU Stopped` (existing) | Stopped GPU instance (`<name>`) | Caller |
| Pause completed: snapshot `ready`, pod deleted, `Stopped` | `GPU Paused` (new) | GPU instance (`<name>`) paused; its files were saved (`<size>` GB) | `requested_by` |
| Pause failed (any of the six [pause failures](#pause-and-resume-states-and-failure-handling)) | `GPU Pause Failed` (new) | GPU instance (`<name>`) could not be paused: `<failure_reason>`. It is still running. | `requested_by` |
| `POST /start` accepted | `GPU Started` (existing) | Started GPU instance (`<name>`) | Caller |
| Resume completed: snapshot restored, `Running` | `GPU Resumed` (new) | GPU instance (`<name>`) resumed from its snapshot | `resumed_by` |
| Snapshot unavailable: `snapshot_unsupported` or `snapshot_incompatible` | `GPU Restore Failed` (new) | GPU instance (`<name>`) could not be restored from its snapshot: `<failure_reason>`. It started fresh with its persistent volume. | `resumed_by` |
| Restore failed: `download_failed`, `checksum_mismatch`, `restore_failed` or `restore_timeout` | `GPU Restore Failed` (new) | Same as above | `resumed_by` |

**When no entry is written:**

- **Validation errors** on `POST /stop` or `POST /start`: nothing changed, so the user sees
  only the error response, as today.
- **Start with no `ready` snapshot** (after `Killed` or `Preempted`): only the existing
  `GPU Started` entry is written.
- **Pause and resume disabled (`runc`):** only the existing `GPU Stopped` and `GPU Started`
  entries are written.

The four new event types are added to `pkg/constants/audit_events.go` and its list of
event types. No new system actor is needed, because every new entry names a user.

Result entries are written from the sync loop, which can see the same result more than
once. Each one therefore sets:

- `id`: a UUID derived from the snapshot ID and the event type, so a repeat is discarded.
- `occurred_at`: the time the result happened, not the time the entry was delivered.

#### Pause Succeeded: Everything That Is Written

When a pause succeeds, the following records change, in this order. Values are
illustrative.

**1. `POST /stop` accepted (API handler, synchronous)**

| Where | Field | Value |
|---|---|---|
| `airuntimes` | `status` | `Stopping` |
| `airuntime_snapshots` | new record | `status: pending`, `requested_by: <caller>`, `snapshot_type: filesystem` |
| `AIRuntime` CR | `spec.stopped` | `true` |
| API response and console | `status`, `reason` | `Stopping`, `null` |
| Audit log | `GPU Stopped` entry | See below |

```json
{
  "service_name": "airuntime-service",
  "organization_id": "org-4h8s2k1x",
  "project_id": "prj-7f3k2m9q",
  "event_type": "GPU Stopped",
  "resource_type": "airuntime",
  "resource_id": "a1b2c3d4-e5f6-7a8b-9c0d-1e2f3a4b5c6d",
  "description": "Stopped GPU instance (my-vllm-runtime)",
  "user_id": "5e7d0a1b-...",
  "request_id": "req-8c1f...",
  "metadata": {
    "name": "my-vllm-runtime",
    "region": "as-south-1",
    "plan_id": "gpu-rtx5090-on-demand",
    "gpu_config_id": "gpu-cfg-rtx5090-32gb",
    "gpu_count": 1
  }
}
```

**2. Pause completed (`airuntime-service` sync, asynchronous)**

`SnapshotJob` is `Ready`, and the pod and GPU claim are deleted. On its next sync,
`airuntime-service` writes:

| Where | Field | Value |
|---|---|---|
| `airuntimes` | `status` | `Stopped` |
| `airuntimes` | `reason` | `null` |
| `airuntime_snapshots` | `status` | `ready` |
| `airuntime_snapshots` | `storage_uri`, `size_bytes`, `sha256` | From the `SnapshotJob` status |
| `airuntime_snapshots` | `runtime_class`, `driver_version`, `image_digest` | From the `SnapshotJob` status, for the [compatibility check](#compatibility-checks) on resume |
| `AIRuntime` CR | `status.phase` | `Stopped` |
| `billing-service` | Compute | Existing stop lifecycle event; the compute charge stops |
| `billing-service` | Snapshot storage | `product_id: storage`, `storage_type: snapshot`, `lifecycle_action: create`, `capacity_gb` from `size_bytes` |
| API response and console | `status`, `reason` | `Stopped`, `null` |
| Email | None | A successful pause sends no email, as for today's stop |
| Audit log | `GPU Paused` entry | See below |

```json
{
  "id": "<UUID derived from snapshot ID + GPU Paused>",
  "occurred_at": "2026-12-05T10:00:15Z",
  "service_name": "airuntime-service",
  "organization_id": "org-4h8s2k1x",
  "project_id": "prj-7f3k2m9q",
  "event_type": "GPU Paused",
  "resource_type": "airuntime",
  "resource_id": "a1b2c3d4-e5f6-7a8b-9c0d-1e2f3a4b5c6d",
  "description": "GPU instance (my-vllm-runtime) paused; its files were saved (0.05 GB)",
  "user_id": "5e7d0a1b-...",
  "metadata": {
    "name": "my-vllm-runtime",
    "region": "as-south-1",
    "plan_id": "gpu-rtx5090-on-demand",
    "gpu_config_id": "gpu-cfg-rtx5090-32gb",
    "gpu_count": 1,
    "snapshot_id": "9f1c2b3a-...",
    "snapshot_type": "filesystem",
    "snapshot_size_bytes": 45590000
  }
}
```

- `user_id` is `requested_by`, the user who sent `POST /stop`; `audit-service` resolves the
  user's name and email from it.
- There is no `request_id`, because the entry is not written on a request.
- `storage_uri`, `sha256`, `runtime_class` and `driver_version` are internal and are not
  put in the audit entry.

The other result entries (`GPU Pause Failed`, `GPU Resumed`, `GPU Restore Failed`) have the
same fields. They differ only in:

- `event_type` and `description`: from the table above.
- `metadata.failure_reason`: added on a failure.
- `user_id`: `resumed_by` on a resume.

---

### Infrastructure Changes

The infrastructure requirements needed on GPU nodes running pausable runtimes
(`runc` nodes need no change):

1. **Configure `runsc` (`runsc-root-self` RuntimeClass) with:**
   - `nvproxy = "true"`
   - `overlay2 = "root:self"`
2. **GPU Device Bind Mount:**
   - The GPU Operator creates the GPU device files under `/run/nvidia/driver/dev`, but `runsc` looks for them in host `/dev`. Bind-mount `/run/nvidia/driver/dev/nvidia*` to host `/dev/nvidia*` on each GPU node so the sandbox can access the GPU.
3. **Node version labels:** `gvisor-install.yml` labels each GPU node with every `runsc`
   RuntimeClass it serves and its NVIDIA driver version, so resume can find a compatible
   node.
4. **RootFS cap and scratch disk headroom:**
   - `airuntime-operator` sets `dev.gvisor.flag.overlay2: "root:self,size=<bytes>"` on every pod with pause and resume enabled, from `ROOTFS_SNAPSHOT_LIMIT_GB` (10 GiB).
   - `sr-agent` is configured with `MAX_FS_CAPTURE_BYTES` (10 GiB) and `MIN_SCRATCH_FREE_BYTES` (10 GiB), and checks both before every capture.
5. **Operator rename:** `sr-operator` replaces `sandbox-sr-operator`.

---

### Compatibility Checks

| Compatibility Check | Result | Details |
|---|---|---|
| **End-to-end filesystem snapshot (`["/workspace", "/"]`)** | **PASS** | Verified end-to-end sandbox filesystem capture and restore across both `/workspace` and `/`. |
| **Cross-image drift (`ubuntu-26.04-dev` → `ubuntu-26.04-interpreter`)** | **PASS** | Snapshot captured on `ubuntu-26.04-dev` restored cleanly onto `ubuntu-26.04-interpreter`. |
| **`overlay2: "none"` guard** | **Verified** | Failed with `exit=128` (`no checkpointable filesystems`, empty `multitar.img`); confirms `overlay2` (`root:self` or `all:self`) is required. |
| **`runsc` upgrade (`20260831 → 20261109`)** | **PASS** | RootFS snapshot captured on `runsc-20260831` restored cleanly on `runsc-20261109` (`runsc-root-self`). |
| **GPU pod snapshot contents (`multitar.img`)** | **PASS** | `multitar.img` (`3.0K`) contained only RootFS changes and **zero** `cuda`/`nvidia` libraries or `/dev/nvidia*` devices; `nvidia-smi` worked after restore. |
| **Driver upgrade (`580.159.04 → 615.71.09`)** | **PASS** | Captured on `580.159.04` and restored on `615.71.09` (same `runsc-20261109`); `nvidia-smi` (`615.71.09`) and PyTorch CUDA matmul both passed. |
| **`runsc` + Driver upgraded together** | **PASS** | Captured on `(runsc-20260831, 580.159.04)` and restored on `(runsc-20261109, 615.71.09)`; `nvidia-smi` (`615.71.09`) and PyTorch CUDA matmul both passed. |
| **Driver rollback (`615.71.09 → 580.159.04`)** | **PASS** | Captured on `615.71.09` and restored on `580.159.04` (same `runsc-20261109`); `nvidia-smi` (`580.159.04`) and PyTorch CUDA matmul both passed. |

---

### Security and Tenancy

- **Encryption:** Snapshots are encrypted at rest (S3 SSE) and in transit (TLS).
- **Integrity:** The CSI driver verifies the snapshot's sha256 before the container starts.
- **Tenant Isolation:** Snapshots are strictly scoped to their organization, project, and region.
- **Access Control:** Only authenticated, authorized users with access to the runtime can pause or resume it.
- **Audit Logging:** Every pause and resume request and result is recorded in the platform audit log (see [Audit Logging](#audit-logging)).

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
