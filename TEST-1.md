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
- **Clear resume failures:** If no usable snapshot is found when `POST /start` is sent,
  the AIRuntime starts fresh with its persistent volume. If the restore fails after that,
  the AIRuntime returns to `Stopped`. In both cases the user is told why in `reason` and
  by email.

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
  On pause, it runs `runsc fscheckpoint` on the container's RootFS overlay without
  capturing CPU RAM or GPU memory, compresses it to `.tar.zst` and uploads it to S3. If any step fails, the workload is left running untouched.
- **Checkpoint CSI driver (`checkpoint.csi.neev.io`):** On resume, downloads the snapshot
  from S3, verifies its sha256, and provides it on the node before the container starts.

`sandbox-sr-operator` is renamed to `sr-operator` (DaemonSet `sr-agent`), as it now serves
both sandboxes and AIRuntimes.

---

### Eligibility and Pre-requisites

For a runtime to support pause and resume, it must meet the following requirements:

1. **Opted in at create time:** `pauseResumeEnabled = true`.
2. **gVisor Runtime Environment (`runsc`):** The AIRuntime runs under the `runsc`
   RuntimeClass, so gVisor can save and restore its RootFS. Runtimes on `runc` keep the
   existing stop and start.
3. **Supported Billing Plans:** Only On-Demand runtimes can be paused. While paused,
   GPU compute is not billed and the GPU is freed.

---

### Implementation Plan

#### Filesystem Capture (`runsc fscheckpoint`)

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
| `--path /` | Captures the RootFS overlay, the writable layer over the image: packages, binaries, configuration. `/` is the container's root, which is how `runsc` names the RootFS. |
| `--direct` | Writes `multitar.img` with `O_DIRECT` when the scratch filesystem supports it, so the capture does not fill the container's page cache while the workload runs. |
| `--leave-running` | The workload keeps running on the GPU during the capture. If anything fails, the runtime is untouched. |

Just before the capture, `sr-agent` writes an empty marker file, `/.neev-capture-marker`, in the
container with `runsc exec /bin/sh`. `runsc fscheckpoint` can exit cleanly having captured
nothing, so a capture without the marker fails as `empty_capture`. An image without
`/bin/sh`, or with a read-only root, cannot take the marker; it is captured without one, and
an empty capture is then accepted. The marker is removed from the container after the capture.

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
   rules (`Running` phase). Because `pauseResumeEnabled = true`, it creates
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
   `SnapshotJob` on its worker node, and captures the container's RootFS overlay to
   the node's scratch directory. It does not capture CPU RAM or GPU memory, and the workload keeps
   running on the GPU during the capture:
   ```bash
   runsc --root /run/containerd/runsc/k8s.io fscheckpoint \
     --image-path=/var/lib/neev-checkpoint-scratch/<namespace>/<snapshot-job-name>/checkpoint \
     --path / \
     --direct \
     --leave-running \
     <container-id>
   ```
5. **Upload to S3 & SnapshotJob Ready:**
   Compresses the capture with `zstd` to `.tar.zst` and uploads it to S3 bucket
   `airuntime-snapshots`. Updates the `SnapshotJob` to `Ready`
   with `storageURI`, size, and `sha256`.
6. **Pod Deletion, Database Record & Teardown:**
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
            AG -->|"7"| C7
        end
    end

    S3[("S3 Object Storage<br/>airuntime-snapshots bucket")]

    U -->|"1. POST /stop (pause request)"| AS
    AS -->|"2. validate Running,<br/>create snapshot record,<br/>phase Stopping"| DB
    AS -->|"3. patch spec.stopped = true<br/>(returns 202 Stopping)"| CR
    CR -->|"4. operator watches,<br/>sees spec.stopped"| AO
    AO -->|"5. create SnapshotJob<br/>(stored in API server)"| SJ
    SJ -->|"6. agent watches,<br/>claims job for its node"| AG
    C7 -->|"8. zstd + upload"| S3
    AG -->|"9. update SnapshotJob Ready<br/>(URI, size, sha256)"| SJ
    SJ -->|"10. operator sees Ready"| AO
    AO -->|"11. delete pod + GPU claim,<br/>phase Stopped"| CR
    CR -->|"12. status sync: Stopped"| AS
    AS -->|"13. mark snapshot ready,<br/>stop compute billing"| DB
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

#### Pause States and Failure Handling

A pause can fail at two points:

- **Validation error (synchronous).** `POST /stop` is rejected before the pause starts,
  and the error is returned in the response.
- **Pause failure (asynchronous).** `POST /stop` returns `202`, but saving the snapshot
  fails later. The error is shown in the AIRuntime's `reason` field and sent by email.

| | Validation error (synchronous) | Pause failure (asynchronous) |
|---|---|---|
| When it occurs | When `POST /stop` is checked, before the pause starts | After `202`, while the AIRuntime is `Stopping` |
| Response to `POST /stop` | `400`, `404` or `500` with `code` and `message` | `202` with `status: Stopping` |
| Where the user sees the error | In the `POST /stop` response | In the AIRuntime's `reason` field, and by email to the organization owners |
| Error shown to the user | Error code and message, in the response | Error message, in `reason` |
| How long the error is shown | Only in that response | Until the user stops the AIRuntime again |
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
| `404` | `not_found` | The AIRuntime does not exist in the project. | airuntime not found |
| `500` | `internal_server_error` | The plan check, database update or CR patch fails. | failed to stop GPU Instance |

##### Pause State Diagram

```mermaid
%%{init: {"themeVariables": {"fontSize": "18px"}}}%%
stateDiagram-v2
    direction LR

    state "Running" as S1
    S1 : airuntimes DB status = Running
    S1 : airuntime_snapshots DB status = none
    S1 : CR spec.stopped = false
    S1 : CR status.phase = Running
    S1 : SnapshotJob = none

    state "Stop accepted" as S2
    S2 : airuntimes DB status = Stopping
    S2 : airuntime_snapshots DB status = pending
    S2 : CR spec.stopped = true
    S2 : CR status.phase = Stopping
    S2 : SnapshotJob = none

    state "Pause started" as S3
    S3 : airuntimes DB status = Stopping
    S3 : airuntime_snapshots DB status = pending
    S3 : CR spec.stopped = true
    S3 : CR status.phase = Stopping
    S3 : SnapshotJob = Pending

    state "Capturing and uploading" as S4
    S4 : airuntimes DB status = Stopping
    S4 : airuntime_snapshots DB status = pending
    S4 : CR spec.stopped = true
    S4 : CR status.phase = Stopping
    S4 : SnapshotJob = Running

    state "CR Stopped" as S5
    S5 : airuntimes DB status = Stopping
    S5 : airuntime_snapshots DB status = pending
    S5 : CR spec.stopped = true
    S5 : CR status.phase = Stopped, snapshot stored
    S5 : SnapshotJob = Ready

    state "Stopped" as S6
    S6 : airuntimes DB status = Stopped
    S6 : airuntime_snapshots DB status = ready, storage_uri set
    S6 : CR spec.stopped = true
    S6 : CR status.phase = Stopped
    S6 : SnapshotJob = Ready, kept for resume

    state "Job failed" as FJ
    FJ : airuntimes DB status = Stopping
    FJ : airuntime_snapshots DB status = pending
    FJ : CR spec.stopped = true
    FJ : CR status.phase = Stopping
    FJ : SnapshotJob = Failed, failureReason set

    state "CR back to Running" as F1
    F1 : airuntimes DB status = Stopping
    F1 : airuntime_snapshots DB status = pending
    F1 : CR spec.stopped = true
    F1 : CR status.phase = Running, failureReason set
    F1 : SnapshotJob = deleted

    state "Running with error" as F2
    F2 : airuntimes DB status = Running, reason = error message
    F2 : airuntime_snapshots DB status = failed, failure_reason = reason
    F2 : CR spec.stopped = false
    F2 : CR status.phase = Running
    F2 : SnapshotJob = none

    [*] --> S1
    S1 --> S2 : 1. POST /stop (airuntime-service)
    S2 --> S3 : 2. job created (airuntime-operator)
    S3 --> S4 : 3. capture started (sr-operator)
    S4 --> S5 : 4. job Ready, pod and GPU deleted (airuntime-operator)
    S5 --> S6 : 5. CR synced to DB (airuntime-service)
    S6 --> [*] : final state = Stopped (pause succeeded)

    S4 --> FJ : F1. capture or upload failed, job marked Failed (sr-operator)
    FJ --> F1 : F2. sees job Failed, deletes job, updates CR (airuntime-operator)
    S4 --> F1 : no Ready in 10 minutes, timeout (airuntime-operator)
    F1 --> F2 : F3. CR synced to DB, stop withdrawn (airuntime-service)
    F2 --> [*] : final state = Running (pause failed)

    classDef ok fill:#e8f5e9,stroke:#2e7d32
    classDef fail fill:#fdecea,stroke:#c62828
    class S2,S3,S4,S5,S6 ok
    class FJ,F1,F2 fail
```

##### Pause Failures (Asynchronous)

| Error | When it occurs | Message shown to the user |
|---|---|---|
| `timeout` | The `SnapshotJob` does not reach `Ready` within 10 minutes of the stop. | Stop timed out before the instance's files were saved. Please retry. |
| `checkpoint_failed` | `runsc fscheckpoint` exits with an error, the region cannot run a `SnapshotJob` (no CRD or no permission), or the capture does not hold the RootFS. | Stop failed while capturing the instance's files. Please retry; contact support if this keeps happening. |
| `empty_capture` | `runsc fscheckpoint` exits cleanly but the capture does not hold the marker, so nothing was saved. | Stop failed because no files were captured from the instance. Please retry; contact support if this keeps happening. |
| `interrupted` | `sr-agent` on the GPU node restarts during the capture, and the retried capture does not finish either. | Stop was interrupted before it finished. Please retry. |
| `store_failed` | The upload to S3 fails after its retries. | Stop failed while saving the captured files. Please retry; contact support if this keeps happening. |

For all five failures:

1. The `SnapshotJob` is marked `Failed` with the error code.
2. The partial capture is deleted.
3. The existing pod keeps running and the GPU stays allocated; compute is still charged.
4. The AIRuntime status returns to `Running`.
5. Once `airuntime-service` syncs the failure, the stop is withdrawn, the error message is set in `reason`, the organization owners are emailed once and a `GPU Pause Failed` audit entry is written.
6. The message stays in `reason` until the user stops the AIRuntime again; that stop clears it.

The message is returned in the existing `reason` field of the AIRuntime response, so
`GET` and `List` show it with no API change, and the console reads it from there:

```json
{
  "id": "a1b2c3d4-e5f6-7a8b-9c0d-1e2f3a4b5c6d",
  "name": "my-vllm-runtime",
  "pauseResumeEnabled": true,
  "status": "Running",
  "reason": "Stop failed while saving the captured files. Please retry; contact support if this keeps happening.",
  ...
}
```

The email uses the existing GPU AI Instance failure template:

| Part | Text |
|---|---|
| Subject and headline | GPU AI Instance Stop Failed |
| Summary | We could not stop your GPU AI Instance '`<name>`'. It is still running and compute charges continue. |
| Reason | The message from the table above |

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
    AG -->|"9. update SnapshotJob Failed<br/>(checkpoint_failed, empty_capture,<br/>interrupted or store_failed)"| SJ
    SJ -->|"10. operator sees Failed"| AO
    AO -->|"11. phase Running + PauseFailed,<br/>pod and GPU kept"| CR
    CR -->|"12. status sync: Running"| AS
    AS -->|"13. patch spec.stopped = false"| CR
    AS -->|"14. mark snapshot record failed<br/>(failure_reason)"| DB
    AS -->|"15. email the org owners<br/>(Stop Failed, reason)"| U
```

---

### Resume Flow

Resume is triggered through the existing start API (`POST .../airuntimes/{id}/start`). A start
request is handled according to whether pause and resume was enabled when the AIRuntime was
created:

- **Pause and resume disabled (`runc`):** The existing start behaviour applies. A new pod
  is created with the persistent volume attached.
- **Pause and resume enabled (`runsc`):** The steps below apply.

1. The user calls `POST /start`. `airuntime-service` reads the runtime from the `airuntimes`
   table and runs the existing start checks. It also reads the runtime's `ready` snapshot from
   `airuntime_snapshots`. If there is none, the AIRuntime starts fresh with its persistent
   volume.

2. **Billing & GPU Reservation (`airuntime-service`):**
   Unchanged from today's start: validates the active plan and funds with `billing-service`,
   reserves GPUs with `inventory-service`, then marks the runtime `Pending` in DB.

3. `airuntime-service` sets `spec.stopped = false` on the `AIRuntime` CR, and `spec.restore`
   when there is a snapshot, then returns `202 Pending`. The rest of the CR is unchanged
   from before the pause.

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
       imageDigest: <image digest recorded at pause>
   ```

4. **Pod Creation (`airuntime-operator`):**
   - Watches `AIRuntime` CR and sees `spec.restore` set.
   - Rebuilds the pod from the compute, env, ports and PVC already in the CR, under the AIRuntime's own gVisor runtime class. A filesystem snapshot can be restored under any runtime class, so the class it was taken under is not needed. The container image is pinned to `spec.restore.imageDigest`, since the RootFS changes apply only on the image they were captured over.
   - Adds `dev.gvisor.internal.restore.fs-image-path`, `ckpt-gate` (`objectRef`, `sha256` from `spec.restore`, and a `restoreId` unique to this start):

   ```yaml
   metadata:
     annotations:
       dev.gvisor.internal.restore.fs-image-path: /var/lib/neev-checkpoint-scratch/<namespace>/<snapshot-job-name>/checkpoint
   spec:
     runtimeClassName: <the AIRuntime's gVisor runtime class, e.g. runsc-20261109>
     volumes:
     - name: ckpt-gate
       csi:
         driver: checkpoint.csi.neev.io
         volumeAttributes:
           objectRef: s3://airuntime-snapshots/<namespace>/<runtime_id>/<snapshot_id>.tar.zst
           sha256: <recorded-sha256>
           restoreId: <snapshot-job-name>-<start time>
   ```

5. **Scheduling (Kubernetes scheduler):**
   Places the restore pod on a GPU node of the reserved GPU type that is labelled ready for the gVisor runtime class. Phase moves to `Deploying`.

6. **CSI Snapshot Download:**
   Before the container starts, `checkpoint.csi.neev.io` on that node downloads the `.tar.zst` file from S3 to `/var/lib/neev-checkpoint-scratch/<namespace>/<restoreId>/checkpoint/` and verifies its `sha256`. If the download or the check fails, the driver refuses the mount and kubelet keeps retrying it, so the pod waits in `ContainerCreating` until the restore ends as `restore_timeout` (see Restore Failures).

7. **Container Restore & Startup (`runsc`):**
   - `runsc` restores RootFS from `fs-image-path`, attaches the CephFS PVC, and starts the container fresh.
   - Once `Ready`, `airuntime-operator` sets phase `Running`, deletes the snapshot's `SnapshotJob` (its blob-gc finalizer, run by `sr-operator`, deletes the S3 object) and records `status.restore.completedAt`.
   - `airuntime-service` syncs `Running` and restarts compute billing, then deletes the snapshot record and clears `spec.restore`.
   - If `runsc` rejects the RootFS image, or the pod is not `Ready` within 10 minutes, the AIRuntime returns to `Stopped`.

#### Resume Flow Diagram

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 60, "rankSpacing": 90, "padding": 20}}}%%
flowchart LR
    U["Customer"]

    subgraph CP["Control Plane (CP)"]
        direction TB
        AS["airuntime-service<br/>(API and reconciler)"]
        DB[("airuntime-service DB<br/>airuntimes,<br/>airuntime_snapshots")]
        INV["inventory-service"]
    end

    subgraph DP["Data Plane (DP - Regional Kubernetes Cluster)"]
        direction LR
        subgraph API["Kubernetes API server"]
            direction TB
            CR["AIRuntime CR<br/>(pauseResumeEnabled = true)"]
            SJ["SnapshotJob<br/>(from the pause)"]
            RP["Restore pod (runsc)"]
        end

        AO["airuntime-operator"]
        SR["sr-operator"]

        subgraph Node["GPU node ready for the gVisor class"]
            direction TB
            KL["Restore pod bound to this node<br/>(kubelet prepares volumes,<br/>container not started yet)"]
            subgraph CSIPOD["Checkpoint CSI driver<br/>(DaemonSet pod on this node)"]
                CSI["download snapshot from S3,<br/>verify sha256"]
            end
            R10["gVisor restores the RootFS<br/>(fs-image-path)"]
            R11["Container starts from its entrypoint<br/>(fresh processes, fresh GPU context,<br/>CephFS PVC attached)"]
            KL -->|"9. before container start,<br/>kubelet calls the CSI driver"| CSI
            CSI -->|"11. snapshot in place"| R10
            R10 -->|"12"| R11
        end
    end

    S3[("S3 Object Storage<br/>airuntime-snapshots bucket")]

    U -->|"1. POST /start (resume)"| AS
    AS -->|"2. read the Stopped row and the<br/>latest snapshot (ready)"| DB
    AS -->|"3. reserve a GPU"| INV
    AS -->|"4. airuntimes = Pending,<br/>snapshot resumed_by set"| DB
    AS -->|"5. patch CR: stopped = false,<br/>spec.restore (snapshotId, storageUri,<br/>sha256, imageDigest), returns 202 Pending"| CR
    CR -->|"6. sees spec.restore"| AO
    AO -->|"7. create restore pod: own gVisor class,<br/>snapshot image digest, GPU claim, PVC,<br/>fs-image-path, ckpt-gate"| RP
    RP -->|"8. scheduler binds the pod<br/>to a ready GPU node"| KL
    S3 -->|"10. download snapshot"| CSI
    R11 -->|"13. pod Ready"| AO
    AO -->|"14. phase Running,<br/>status.restore.completedAt"| CR
    AO -->|"15. delete SnapshotJob"| SJ
    SJ -->|"16. blob-gc finalizer"| SR
    SR -->|"17. delete snapshot object"| S3
    CR -->|"18. reconciler syncs Running,<br/>resumes compute billing"| AS
    AS -->|"19. delete snapshot record"| DB
    AS -->|"20. clear spec.restore"| CR
```

#### Resume State Diagram

```mermaid
%%{init: {"themeVariables": {"fontSize": "18px"}}}%%
stateDiagram-v2
    direction LR

    state "Stopped (paused)" as R1
    R1 : airuntimes DB status = Stopped
    R1 : airuntime_snapshots DB status = latest row ready, or none ready
    R1 : CR spec = stopped true, no restore
    R1 : CR status.phase = Stopped
    R1 : Restore pod = none
    R1 : SnapshotJob = Ready

    state "Start accepted" as R2
    R2 : airuntimes DB status = Deploying
    R2 : airuntime_snapshots DB status = ready, resumed_by set
    R2 : CR spec = stopped false, restore set
    R2 : CR status.phase = Deploying
    R2 : Restore pod = none
    R2 : SnapshotJob = Ready

    state "Restore pod created" as R3
    R3 : airuntimes DB status = Deploying
    R3 : airuntime_snapshots DB status = ready
    R3 : CR spec = stopped false, restore set
    R3 : CR status.phase = Deploying
    R3 : Restore pod = created, waiting for the snapshot
    R3 : SnapshotJob = Ready

    state "Restoring" as R4
    R4 : airuntimes DB status = Deploying
    R4 : airuntime_snapshots DB status = ready
    R4 : CR spec = stopped false, restore set
    R4 : CR status.phase = Deploying
    R4 : Restore pod = snapshot downloaded, RootFS restored
    R4 : SnapshotJob = Ready

    state "CR Running" as R5
    R5 : airuntimes DB status = Deploying
    R5 : airuntime_snapshots DB status = ready
    R5 : CR spec = stopped false, restore set
    R5 : CR status.phase = Running, restore completed
    R5 : Restore pod = Ready
    R5 : SnapshotJob = deleted, S3 object deleted

    state "Running" as R6
    R6 : airuntimes DB status = Running
    R6 : airuntime_snapshots DB status = row deleted
    R6 : CR spec = stopped false, no restore
    R6 : CR status.phase = Running
    R6 : Restore pod = Ready
    R6 : SnapshotJob = none

    state "Start rejected" as RV
    RV : airuntimes DB status = Stopped
    RV : airuntime_snapshots DB status = ready, kept for the next start
    RV : CR spec = stopped true, no restore
    RV : CR status.phase = Stopped
    RV : Restore pod = none
    RV : SnapshotJob = Ready, kept

    state "Fresh start accepted" as RN1
    RN1 : airuntimes DB status = Deploying
    RN1 : airuntime_snapshots DB status = unchanged, nothing to restore
    RN1 : CR spec = stopped false, no restore
    RN1 : CR status.phase = Deploying
    RN1 : Restore pod = fresh runsc pod with the persistent volume
    RN1 : SnapshotJob = none

    state "Running fresh" as RN2
    RN2 : airuntimes DB status = Running, reason set if snapshot_unsupported
    RN2 : airuntime_snapshots DB status = unchanged
    RN2 : CR spec = stopped false, no restore
    RN2 : CR status.phase = Running
    RN2 : Restore pod = Ready, no files restored
    RN2 : SnapshotJob = none

    state "CR Stopped, restore failed" as RF1
    RF1 : airuntimes DB status = Deploying
    RF1 : airuntime_snapshots DB status = ready
    RF1 : CR spec = stopped false, restore set
    RF1 : CR status.phase = Stopped, restore failureReason set
    RF1 : Restore pod = deleted, GPU claim deleted
    RF1 : SnapshotJob = Ready

    state "Stopped with error" as RF2
    RF2 : airuntimes DB status = Stopped, reason = error message
    RF2 : airuntime_snapshots DB status = ready, kept for the next start
    RF2 : CR spec = stopped false, restore set
    RF2 : CR status.phase = Stopped
    RF2 : Restore pod = none
    RF2 : SnapshotJob = Ready, kept

    [*] --> R1
    R1 --> R2 : 1. POST /start (airuntime-service)
    R2 --> R3 : 2. restore pod created (airuntime-operator)
    R3 --> R4 : 3. snapshot downloaded and verified, RootFS restored (CSI driver, gVisor)
    R4 --> R5 : 4. pod Ready, SnapshotJob deleted (airuntime-operator), S3 object deleted (sr-operator)
    R5 --> R6 : 5. CR synced to DB, snapshot row deleted (airuntime-service)
    R6 --> [*] : final state = Running (resume succeeded)

    R1 --> RV : V1. POST /start rejected, 400, 404, 500 or 503 (airuntime-service)
    RV --> [*] : final state = Stopped (start rejected)

    R1 --> RN1 : N1. POST /start, no ready snapshot or snapshot_unsupported (airuntime-service)
    RN1 --> RN2 : N2. pod Ready, CR synced to DB (airuntime-operator, airuntime-service)
    RN2 --> [*] : final state = Running (fresh, no files restored)

    R3 --> RF1 : F1. restore_failed or restore_timeout, pod deleted (airuntime-operator)
    RF1 --> RF2 : F2. CR synced to DB, GPU hold released, user emailed (airuntime-service)
    RF2 --> [*] : final state = Stopped (restore failed)

    classDef ok fill:#e8f5e9,stroke:#2e7d32
    classDef fail fill:#fdecea,stroke:#c62828
    classDef warn fill:#fff8e1,stroke:#f9a825
    class R2,R3,R4,R5,R6 ok
    class RV,RF1,RF2 fail
    class RN1,RN2 warn
```

#### Resume Failures

A resume can fail in three ways. The persistent volume is kept in every case.

| | Validation error | Snapshot unavailable | Restore failed |
|---|---|---|---|
| When it occurs | `POST /start` is checked, before anything changes | `POST /start` is accepted, but the snapshot cannot be restored | After `202`, while the restore pod starts |
| Response to `POST /start` | `400`, `404`, `500` or `503` with `code` and `message` | `202` | `202` |
| AIRuntime after the failure | Stays `Stopped` | Starts fresh with its persistent volume and goes to `Running` | Back to `Stopped`; the restore pod is deleted and the GPU released |
| Snapshot | Kept `ready` for the next start | Not restored | Kept `ready`; the next start tries the restore again |
| Compute billing | Not charged | Charged from `Running` | Not charged: billing starts only at `Running` |
| Where the user sees the error | In the `POST /start` response | In `reason`, and by email to the user who resumed | In `reason`, and by email to the user who resumed |
| How long the error is shown | Only in that response | Until the user stops or starts the AIRuntime again | Until the user starts the AIRuntime again |

##### Validation Errors (Synchronous)

The start API validates the request before the AIRuntime, its CR or its snapshot is
changed. A rejected request returns an error instead of `202 Accepted`, in the existing
error body:

- The AIRuntime stays `Stopped`.
- The snapshot stays `ready` in the database and in S3, and the next `POST /start` uses it.
- No GPU is held and nothing is charged.
- The error is shown only in the response; `reason` is not set and no email is sent.

```json
{
  "code": "insufficient_resources",
  "message": "No GPUs available in the selected region"
}
```

| HTTP Status | Error Code | When it occurs | Message shown to the user |
|---|---|---|---|
| `400` | `invalid_status` | The AIRuntime is not `Stopped`, `Killed` or `Preempted`, or its status changed during the request. | cannot start a GPU Instance in status `<status>` |
| `400` | `invalid_plan_id` | The AIRuntime's plan is no longer active. | the GPU Instance plan is no longer active |
| `400` | `insufficient_resources` | The organization's credits cannot cover one hour. | Your available credits are too low to run this deployment for 1 hour. Please add credits to continue. |
| `400` | `insufficient_resources` | No GPU of the AIRuntime's type is free in the region. | No GPUs available in the selected region |
| `400` | `insufficient_resources` | No GPU node in the region is ready for the gVisor runtime class. | No GPUs that support pause and resume are available in the selected region |
| `400` | `invalid_config_id` | The GPU configuration is no longer offered for GPU Instances. | The selected GPU configuration is not available for GPU Instances |
| `404` | `not_found` | The AIRuntime does not exist in the project. | airuntime not found |
| `503` | `service_unavailable` | Which nodes are ready for the gVisor runtime class is still being checked. | Pause and resume support in the region is being checked; try again shortly |
| `503` | `service_unavailable` | GPU availability is being refreshed. | GPU availability is being refreshed; try again shortly |
| `503` | `service_unavailable` | The GPU hold came back pinned to a node, which a pause-enabled runtime must not have. | GPUs that support pause and resume could not be reserved; try again shortly |
| `500` | `internal_server_error` | Reading the AIRuntime or its snapshot, the plan or funds check, the database update or the CR patch fails. | failed to start GPU Instance |

##### Snapshot Unavailable (Synchronous)

`airuntime-service` restores only the AIRuntime's latest snapshot, and only when it is
`ready`. When the snapshot cannot be restored, the request is not rejected: it is accepted
with `202`, `spec.restore` is not set, and the AIRuntime starts with a fresh `runsc` pod and
its persistent volume.

| Case | When it occurs | Shown to the user |
|---|---|---|
| `snapshot_unsupported` | The latest snapshot is `ready`, but its `snapshot_type` is not one this release can restore. | Set in `reason` and emailed to the user who resumed: "The saved files could not be restored. The instance started fresh with its persistent volume." |
| No snapshot | There is no `ready` snapshot to restore: the AIRuntime was never paused, its latest stop stored no snapshot, or its snapshot was already restored. An older `ready` snapshot is never restored instead, because it is missing the files changed after it. | Nothing: there are no saved files to lose, so this is a plain start. |

##### Restore Failures (Asynchronous)

A restore can still fail after `POST /start` is accepted. When it does, the AIRuntime goes
back to `Stopped`, not `Failed`, so the user can start it again. The error is shown in
`reason` and sent by email.

| Error | When it occurs | Message shown to the user |
|---|---|---|
| `restore_failed` | `runsc` rejects the RootFS image, or the restored container fails to start: it waits in `StartError`, `RunContainerError` or `CrashLoopBackOff`, or exits with an error. | Resume failed: the saved files could not be restored. The instance is stopped. Try starting it again. |
| `restore_timeout` | The restore pod is not `Ready` within 10 minutes of the start, for example because the checkpoint CSI driver cannot download the snapshot or its `sha256` does not match. | Resume failed: restoring the saved files took too long. The instance is stopped. Try starting it again. |

For both errors:

1. `airuntime-operator` detects the failure and records it on the CR in `status.restore`,
   with the error code as `failureReason`.
2. `airuntime-operator` deletes the restore pod and its GPU claim, so the GPU is released,
   and sets the CR phase to `Stopped`.
3. On its next sync, `airuntime-service` sets the AIRuntime `Stopped` with the error message
   in `reason` and releases the GPU hold. Compute was never charged.
4. The snapshot record stays `ready`, and the `SnapshotJob` and the S3 object are kept, so
   the next `POST /start` tries the restore again.
5. `airuntime-service` emails the user who resumed (`resumed_by`) and writes a
   `GPU Restore Failed` audit entry.
6. The message stays in `reason` until the user starts the AIRuntime again.

The message is returned in the existing `reason` field, so `GET` and `List` show it with no
API change, and the console reads it from there:

```json
{
  "id": "a1b2c3d4-e5f6-7a8b-9c0d-1e2f3a4b5c6d",
  "name": "my-vllm-runtime",
  "pauseResumeEnabled": true,
  "status": "Stopped",
  "reason": "Resume failed: the saved files could not be restored. The instance is stopped. Try starting it again.",
  ...
}
```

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
- The value is immutable: an existing AIRuntime cannot switch between `runsc` and `runc`.
- Pause and resume needs an on-demand plan. A create with `pauseResumeEnabled = true` on a
  reserved plan is rejected, so a paused AIRuntime is never on a reserved plan.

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

Today's create errors, plus:

| HTTP Status | Error Code | When it occurs | Message shown to the user |
|---|---|---|---|
| `400` | `invalid_request` | `pauseResumeEnabled = true` with a reserved plan. | pause and resume needs an on-demand plan |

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

The AIRuntime returns to `Running` on the same pod and GPU, and `reason` says why for 1 hour:

```json
{
  "id": "a1b2c3d4-e5f6-7a8b-9c0d-1e2f3a4b5c6d",
  "name": "my-vllm-runtime",
  "pauseResumeEnabled": true,
  "status": "Running",
  "reason": "Stop failed while saving the captured files. Please retry; contact support if this keeps happening.",
  ...
}
```

**Error Responses**

Unchanged from today's stop API:

| HTTP Status | Error Code | Description |
|---|---|---|
| `400` | `invalid_status` | The AIRuntime is in a status that cannot be stopped. |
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

If the restore fails after `202`, the AIRuntime returns to `Stopped`, the GPU is released,
and `reason` says why for 1 hour:

```json
{
  "id": "a1b2c3d4-e5f6-7a8b-9c0d-1e2f3a4b5c6d",
  "name": "my-vllm-runtime",
  "pauseResumeEnabled": true,
  "status": "Stopped",
  "reason": "Resume failed: the saved files could not be restored and were removed. The instance is stopped. Starting it again starts it fresh.",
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
CREATE TYPE airuntime_snapshot_type AS ENUM ('filesystem');
CREATE TYPE airuntime_snapshot_status AS ENUM ('pending', 'ready', 'failed');

CREATE TABLE airuntime_snapshots (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    airuntime_id UUID NOT NULL REFERENCES airuntimes(id) ON DELETE CASCADE,
    requested_by UUID,                    -- user who sent POST /stop, or for an API key the runtime's creator
    resumed_by UUID,                      -- user who sent POST /start, set on resume
    name VARCHAR(255) NOT NULL,
    snapshot_type airuntime_snapshot_type NOT NULL DEFAULT 'filesystem', -- future: memory/full
    status airuntime_snapshot_status NOT NULL,
    failure_reason VARCHAR(64),           -- checkpoint_failed, empty_capture, interrupted, store_failed, timeout, internal_error; not_captured for a stop with nothing to capture
    storage_uri TEXT,                     -- set when ready
    size_bytes BIGINT,                    -- set when ready
    sha256 TEXT,                          -- set when ready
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
| `POST /start` (resume) accepted | `9f1c...` | `a1b2...` | `5e7d...` | `7c2a...` | `snap-my-vllm-runtime-pause` | `filesystem` | `ready` | `NULL` | `s3://airuntime-snapshots/.../sj-9f1c.tar.zst` | 45.59 MB | `3a7bd3e2...` | `10:00:00` | `12:00:00` |
| Restore failed, AIRuntime back to `Stopped` (record and S3 object kept) | `9f1c...` | `a1b2...` | `5e7d...` | `7c2a...` | `snap-my-vllm-runtime-pause` | `filesystem` | `ready` | `NULL` | `s3://airuntime-snapshots/.../sj-9f1c.tar.zst` | 45.59 MB | `3a7bd3e2...` | `10:00:00` | `12:00:00` |
| Resume succeeded | record deleted | | | | | | | | | | | | |

A pause ends as either `ready` or `failed`, never both. A `ready` record is deleted only after a successful resume.
- **Automatic Cleanup (`ON DELETE CASCADE`):** If the customer deletes the AIRuntime, all associated snapshots are automatically pruned.

---

### Billing

Billing follows strict event ordering:

**GPU Compute Billing Freezes Immediately on Pause:**
- As soon as the `SnapshotJob` completes and the pod is deleted, `airuntime-service` sends `lifecycle_action: "pause"` to `billing-service`.
- The GPU compute charge drops to **$0.00 immediately**.

**Snapshot Storage Billed Without Grace Period:**
- Once uploaded, snapshot size (`capacity_gb`) is sent to `billing-service` (`product_id: "storage"`, `storage_type: "snapshot"`, `lifecycle_action: "create"`).
- Storage is billed hourly for as long as the snapshot exists. PoC snapshots were 46–164 MB compressed.
- The CephFS PVC keeps being billed at its own network-storage rate while the runtime is paused, as it is today for a stopped runtime.

**Billing when Pause Fails:**
- The runtime remains in `Running` status; normal compute billing continues unchanged since the workload was not interrupted.

**Billing on Resume:**
- Compute charges resume once the new pod is Ready. The snapshot is deleted from S3, terminating snapshot storage charges.

---

### Audit Logging

Pause and resume use the existing `/stop` and `/start` APIs, so they write the same audit
entries as today: `GPU Stopped` and `GPU Started`. No new entry is written when a pause or
resume succeeds. Two new entries are added only for failures that happen after the API has
returned, because the user must be able to see later why the pause or the restore did not
work.

**When an entry is written:**

| Case | Event type | Description |
|---|---|---|
| `POST /stop` accepted | `GPU Stopped` (existing) | Stopped GPU instance (`<name>`) |
| Pause failed (any of the pause failures) | `GPU Pause Failed` (new) | GPU instance (`<name>`) could not be paused: `<failure_reason>`. It is still running. |
| `POST /start` accepted | `GPU Started` (existing) | Started GPU instance (`<name>`) |
| Snapshot unavailable (`snapshot_unsupported`) | `GPU Restore Failed` (new) | GPU instance (`<name>`) could not be restored from its snapshot: `snapshot_unsupported`. It started fresh with its persistent volume. |
| Restore failed (`restore_failed`, `restore_timeout`) | `GPU Restore Failed` (new) | GPU instance (`<name>`) could not be restored from its snapshot: `<failure_reason>`. It is stopped. |

---

### Infrastructure Changes

The infrastructure requirements needed on GPU nodes running pausable runtimes
(`runc` nodes need no change):

1. **Configure `runsc` (`runsc-root-self` RuntimeClass) with:**
   - `nvproxy = "true"`
   - `overlay2 = "root:self"`
2. **GPU Device Bind Mount:**
   - The GPU Operator creates the GPU device files under `/run/nvidia/driver/dev`, but `runsc` looks for them in host `/dev`. Bind-mount `/run/nvidia/driver/dev/nvidia*` to host `/dev/nvidia*` on each GPU node so the container can access the GPU.

---

### Compatibility Checks

| Compatibility Check | Result | Details |
|---|---|---|
| **`overlay2: "none"` guard** | **Verified** | Failed with `exit=128` (`no checkpointable filesystems`, empty `multitar.img`); confirms `overlay2: "root:self"` is required. |
| **`runsc` upgrade (`20260831 → 20261109`)** | **PASS** | RootFS snapshot captured on `runsc-20260831` restored cleanly on `runsc-20261109` (`runsc-root-self`). |
| **GPU pod snapshot contents (`multitar.img`)** | **PASS** | `multitar.img` (`3.0K`) contained only RootFS changes and **zero** `cuda`/`nvidia` libraries or `/dev/nvidia*` devices; `nvidia-smi` worked after restore. |
| **Driver upgrade (`580.159.04 → 615.71.09`)** | **PASS** | Captured on `580.159.04` and restored on `615.71.09` (same `runsc-20261109`); `nvidia-smi` (`615.71.09`) passed. |
| **`runsc` + Driver upgraded together** | **PASS** | Captured on `(runsc-20260831, 580.159.04)` and restored on `(runsc-20261109, 615.71.09)`; `nvidia-smi` (`615.71.09`) passed. |
| **Driver rollback (`615.71.09 → 580.159.04`)** | **PASS** | Captured on `615.71.09` and restored on `580.159.04` (same `runsc-20261109`); `nvidia-smi` (`580.159.04`) passed. |

---

### Rejected Approaches

| Rejected Approach | Why It Was Rejected |
|---|---|
| **New `/pause` and `/resume` endpoints** | - Two lifecycle pairs that both release the GPU and keep the PVC would confuse users and clients.<br/>- Whether a runtime pauses or stops is decided at create time, so the existing `/stop` and `/start` can carry pause and resume. |
| **Pause and resume (gVisor) for every runtime** | - Some workloads are slower or do not run under gVisor.<br/>- Users who do not need pause and resume should not pay that cost. |
| **Full Memory + CUDA Checkpoint (`cuda-checkpoint` + `runsc checkpoint`)** | - **Snapshot size:** produces **18–39 GB** archives (slow upload/storage) vs **46–164 MB** compressed for a filesystem snapshot.<br/>- **GPU memory cap:** practical uploads require a ~5 GB VRAM limit, excluding almost every inference server.<br/>- **Template-specific steps:** vLLM requires `/pause` + `/sleep` before capture and `/wake_up` + `/resume` on restore.<br/>- **Node/GPU coupling:** requires `cuda-checkpoint` on every node and pod, plus matching GPU model and driver on resume. |
| **vLLM & Triton Weight Offload via PVC** | - Works only for templates with an unload API.<br/>- Still needs `cuda-checkpoint` and a matching GPU and driver.<br/>- Still reloads weights on resume, which the filesystem snapshot also does, for every template. |
| **Re-downloading Models from Central S3 (`validated-models`)** | - Applies only to models from the platform library.<br/>- Same `cuda-checkpoint` and same-GPU requirements as above. |
| **CPU-Only Snapshot (skipping `cuda-checkpoint`)** | - gVisor panics (`nvproxy: object handle is not restorable`) while processes hold the GPU.<br/>- The restored process would have no GPU memory or CUDA context. |
