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

##### Pause Failures (Asynchronous)

A pause can still fail after `POST /stop` is accepted. The workload keeps running during
the capture, so when a pause fails, the AIRuntime goes back to `Running` on the same pod
and GPU.

Three components move a pause along, and they only talk through the AIRuntime CR, the
`SnapshotJob` and the database:

- **`airuntime-service`** handles `POST /stop`: it writes the database and sets
  `spec.stopped` on the CR. Its reconciler then reads the CR every pass and copies what
  the operator wrote into the database. The API returns the `airuntimes` row, so the
  database is what the user sees.
- **`airuntime-operator`** watches the CR. It writes `status.phase` and `status.snapshot`,
  creates the `SnapshotJob`, and deletes the pod and GPU claim.
- **`sr-operator`** on the GPU node runs the `SnapshotJob`: capture, upload, then `Ready`
  or `Failed`.

Every state shows the same five lines:

| Line | What it is | Written by |
|---|---|---|
| `airuntimes DB status` | `status` of the AIRuntime's row in the `airuntimes` table | `airuntime-service` |
| `airuntime_snapshots DB status` | `status` of this pause's row in the `airuntime_snapshots` table | `airuntime-service` |
| `CR spec.stopped` | The stop request on the AIRuntime CR | `airuntime-service` |
| `CR status.phase` | The AIRuntime's phase on the CR | `airuntime-operator` |
| `SnapshotJob` | The capture job's phase | `airuntime-operator` creates it, `sr-operator` runs it |

States 1 to 6 are a pause that succeeds. F1 and F2 are a pause that fails. Each arrow
names the event and, in parentheses, the component that causes it.

```mermaid
%%{init: {"themeVariables": {"fontSize": "18px"}}}%%
stateDiagram-v2
    direction LR

    state "1. Running" as S1
    S1 : airuntimes DB status = Running
    S1 : airuntime_snapshots DB status = none
    S1 : CR spec.stopped = false
    S1 : CR status.phase = Running
    S1 : SnapshotJob = none

    state "2. Stop accepted" as S2
    S2 : airuntimes DB status = Stopping
    S2 : airuntime_snapshots DB status = pending
    S2 : CR spec.stopped = true
    S2 : CR status.phase = Running
    S2 : SnapshotJob = none

    state "3. Pause started" as S3
    S3 : airuntimes DB status = Stopping
    S3 : airuntime_snapshots DB status = pending
    S3 : CR spec.stopped = true
    S3 : CR status.phase = Stopping
    S3 : SnapshotJob = Pending

    state "4. Capturing and uploading" as S4
    S4 : airuntimes DB status = Stopping
    S4 : airuntime_snapshots DB status = pending
    S4 : CR spec.stopped = true
    S4 : CR status.phase = Stopping
    S4 : SnapshotJob = Running

    state "5. CR Stopped" as S5
    S5 : airuntimes DB status = Stopping
    S5 : airuntime_snapshots DB status = pending
    S5 : CR spec.stopped = true
    S5 : CR status.phase = Stopped, snapshot stored
    S5 : SnapshotJob = Ready

    state "6. Stopped" as S6
    S6 : airuntimes DB status = Stopped
    S6 : airuntime_snapshots DB status = ready
    S6 : CR spec.stopped = true
    S6 : CR status.phase = Stopped
    S6 : SnapshotJob = Ready, kept for resume

    state "F1. CR back to Running" as F1
    F1 : airuntimes DB status = Stopping
    F1 : airuntime_snapshots DB status = pending
    F1 : CR spec.stopped = true
    F1 : CR status.phase = Running, pause failed
    F1 : SnapshotJob = deleted

    state "F2. Running with error" as F2
    F2 : airuntimes DB status = Running, reason = error
    F2 : airuntime_snapshots DB status = failed
    F2 : CR spec.stopped = false
    F2 : CR status.phase = Running
    F2 : SnapshotJob = none

    [*] --> S1
    S1 --> S2 : POST /stop (airuntime-service)
    S2 --> S3 : sees spec.stopped, creates the job (airuntime-operator)
    S3 --> S4 : capture started (sr-operator)
    S4 --> S5 : job Ready, pod and GPU deleted (sr-operator, airuntime-operator)
    S5 --> S6 : CR synced to DB (airuntime-service)
    S6 --> [*] : POST /start, see Resume Flow

    S4 --> F1 : job Failed or timeout (sr-operator, airuntime-operator)
    F1 --> F2 : CR synced to DB, stop withdrawn (airuntime-service)
    F2 --> S2 : POST /stop again (airuntime-service)

    classDef ok fill:#e8f5e9,stroke:#2e7d32
    classDef fail fill:#fdecea,stroke:#c62828
    class S6 ok
    class F1,F2 fail
```

What each update writes:

| Arrow | Component | What it writes |
|---|---|---|
| 1 to 2 | `airuntime-service` (API) | `airuntimes.status = Stopping`, `reason = NULL`. Inserts the `airuntime_snapshots` row as `pending`. Patches the CR: `spec.stopped = true`, `spec.pauseSnapshotId` = the row's id. Returns `202`. |
| 2 to 3 | `airuntime-operator` | CR `status.phase = Stopping`, `status.snapshot` = id, job name, start time, image digest. Creates the `SnapshotJob`. |
| 3 to 4 | `sr-operator` | `SnapshotJob` phase `Running`. Runs `runsc fscheckpoint` of `/` and uploads it to S3; the workload keeps running. |
| 4 to 5 | `sr-operator`, then `airuntime-operator` | `sr-operator` sets the job `Ready` with the storage URI, size and SHA256. `airuntime-operator` copies them into CR `status.snapshot`, deletes the pod and GPU claim, and sets CR `status.phase = Stopped`. |
| 5 to 6 | `airuntime-service` (reconciler) | Reads the CR. `airuntime_snapshots.status = ready` with `storage_uri`, `size_bytes`, `sha256`, `image_digest`. `airuntimes.status = Stopped`, `stopped_at` set. Stops compute billing and releases the GPU hold. |
| 4 to F1 | `sr-operator`, then `airuntime-operator` | `sr-operator` sets the job `Failed` with the reason and removes the partial capture, or the 10-minute deadline passes. `airuntime-operator` deletes the job, sets CR `status.snapshot.failureReason` and the `PauseFailed` condition, and sets CR `status.phase = Running`. The pod and GPU are never released. |
| F1 to F2 | `airuntime-service` (reconciler) | Reads the CR. Patches CR `spec.stopped = false`, withdrawing the stop. `airuntime_snapshots.status = failed` with `failure_reason`. Emails the organization owners once and writes a `GPU Pause Failed` audit entry. `airuntimes.status = Running`, `reason` = the error message. |
| F2 to 2 | `airuntime-service` (API) | The next `POST /stop` clears `reason`, inserts a new `pending` row (the `failed` row is kept) and starts a new pause. |

What the next request does in each state:

| State | `POST /stop` | `POST /start` | `DELETE` |
|---|---|---|---|
| Running | Starts a pause: `202`, a new `pending` snapshot row | `202`, nothing to do: already running | Deletes the AIRuntime and its snapshot rows |
| Stopping (capturing, uploading or saved) | `202`, nothing to do: the pause is already running | `400 invalid_status`: cannot start while `Stopping` | Deletes the AIRuntime and its snapshot rows |
| Stopped (paused) | `202`, nothing to do: already stopped | Resumes from the `ready` snapshot | Deletes the AIRuntime, its snapshot rows and the stored snapshot |
| Running with the error shown | Starts a new pause: `reason` is cleared, a new `pending` row is created, and the `failed` row is kept | `202`, nothing to do: already running | Deletes the AIRuntime and its snapshot rows |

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

##### Stop Without a Snapshot

The stop is withdrawn only when a live capture fails. When there is no running gVisor
container to capture, withdrawing it would keep the pod and GPU, and every later stop would
be withdrawn the same way. So `airuntime-operator` stops the AIRuntime as a stop without
pause and resume does, without a snapshot:

| Case | When it occurs |
|---|---|
| No pod | The pod was evicted or its node was lost. |
| Container not running | The container is in `CrashLoopBackOff` or waiting to start, or the pod is being deleted. |
| Wrong runtime class | The pod does not run under the AIRuntime's gVisor runtime class. |
| Invalid snapshot id | `spec.pauseSnapshotId` is not a snapshot id. |

The pod and GPU claim are deleted and the AIRuntime goes to `Stopped`; compute billing
stops. The snapshot record is marked `failed` with `checkpoint_failed`. This is not a pause
failure: `reason` is not set, no email is sent and no audit entry is written. The next start
restores the latest `ready` snapshot, if there is one.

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
   ```

4. **Pod Creation (`airuntime-operator`):**
   - Watches `AIRuntime` CR and sees `spec.restore` set.
   - Rebuilds the pod from the image, compute, env, ports and PVC already in the CR, with the snapshot's `runtime_class` as `runtimeClassName` and the container image pinned to the snapshot's `image_digest`.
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
   Before the container starts, `checkpoint.csi.neev.io` on that node downloads the `.tar.zst` file from S3 to `/var/lib/neev-checkpoint-scratch/<namespace>/<snapshot-job-name>/checkpoint/` and verifies its `sha256`. If the download or the check fails, the driver refuses the mount, kubelet keeps retrying it, and the restore ends as `restore_timeout`.

7. **Container Restore & Startup (`runsc`):**
   - `runsc` restores RootFS from `fs-image-path`, attaches the CephFS PVC, and starts the container fresh.
   - Once `Ready`, phase moves to `Running`, compute billing restarts, and the S3 snapshot and DB record are deleted.
   - If `runsc` rejects the RootFS image, or the pod is not `Ready` within 10 minutes, the AIRuntime returns to `Stopped`.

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

A resume can fail before or after `POST /start` is accepted. Data on the persistent volume
is always kept.

| Failure | When | AIRuntime after the failure |
|---|---|---|
| Validation error | `POST /start` is rejected | Stays `Stopped`. The snapshot is not used and is kept for the next start. |
| Snapshot unavailable | `POST /start` finds no usable snapshot | Starts fresh with its persistent volume |
| Restore failure | The restore fails after `202` | Returns to `Stopped`; the GPU is released |

```mermaid
%%{init: {"themeVariables": {"fontSize": "18px"}, "flowchart": {"useMaxWidth": false, "wrappingWidth": 400, "nodeSpacing": 50, "rankSpacing": 60}}}%%
flowchart LR
    S0(["Stopped"]) -->|POST /start| C{"Snapshot<br/>usable?"}
    C -->|yes| P["Pending<br/>GPU reserved, 202"] --> D["Deploying<br/>download, verify sha256,<br/>restore RootFS"] --> R(["Running<br/>files restored<br/>reason: null"])
    C -->|"snapshot_not_found<br/>snapshot_unsupported<br/>snapshot_incompatible"| FP["Pending to Deploying<br/>fresh runsc pod,<br/>persistent volume attached"]
    D -->|"restore_failed<br/>restore_timeout"| F["Delete restore pod,<br/>release GPU"]
    F --> SF(["Stopped"])
    SF --> N["Set reason and email<br/>the user who resumed"]
    FP --> RF(["Running<br/>fresh environment"])
    RF --> N
    N --> N2["Clear reason<br/>after 1 hour"]

    classDef ok fill:#e8f5e9,stroke:#2e7d32
    classDef fail fill:#fdecea,stroke:#c62828
    classDef warn fill:#fff8e1,stroke:#f9a825
    class R ok
    class F,FP fail
    class RF,SF,N,N2 warn
    linkStyle 4,5 stroke:#c62828,color:#c62828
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
| `400` | `invalid_plan_id` | The AIRuntime's plan is no longer active. | the GPU Instance plan is no longer active |
| `400` | `insufficient_resources` | The organization does not have enough funds, or no GPU is free in the region. | Insufficient funds for the selected plan / No GPUs available in the selected region |
| `400` | `invalid_config_id` | The GPU configuration is no longer offered for GPU Instances. | The selected GPU configuration is not available for GPU Instances |
| `404` | `not_found` | The AIRuntime does not exist in the project. | airuntime not found |
| `500` | `internal_server_error` | The plan or funds check, database update or CR patch fails. | failed to start GPU Instance |

##### Snapshot Unavailable (Synchronous)

When the user sends `POST /start`, `airuntime-service` first looks for a snapshot it can
restore. In the cases below there is none. The request is not rejected: it is accepted
with `202`, and the AIRuntime starts with a fresh pod and its persistent volume.

| Case | What happens | Shown to the user |
|---|---|---|
| `snapshot_not_found` | There is no `ready` snapshot: the AIRuntime was `Killed` or `Preempted` without a pause, or its snapshot was deleted after a failed restore. It starts fresh with its persistent volume. | Set in `reason` and emailed to the user who resumed: "No saved files were found. The instance started fresh with its persistent volume." |
| `snapshot_unsupported` | The record's `snapshot_type` is not supported by this release. `spec.restore` is not set and it starts fresh with its persistent volume. | Set in `reason` and emailed to the user who resumed: "The saved files could not be restored. The instance started fresh with its persistent volume." |
| `snapshot_incompatible` | No GPU node in the region can restore the snapshot: none serves its `runsc` runtime class with a compatible driver. It starts fresh on the newest runtime class with its persistent volume. | Set in `reason` and emailed to the user who resumed: "The saved files could not be restored after a platform upgrade. The instance started fresh with its persistent volume." |

##### Restore Failures (Asynchronous)

A restore can still fail after `POST /start` is accepted. When it does, the AIRuntime goes
back to `Stopped` and the GPU is released. The error is shown in `reason` and sent by email.

| Error | When it occurs | Message shown to the user |
|---|---|---|
| `restore_timeout` | The restore pod is not `Ready` within 10 minutes, for example because the snapshot cannot be downloaded or its `sha256` does not match. | Resume failed: restoring the saved files took too long. The instance is stopped. Try starting it again. |
| `restore_failed` | `runsc` rejects the RootFS image. The container waits in `StartError`, `RunContainerError` or `CrashLoopBackOff` while restoring. | Resume failed: the saved files could not be restored and were removed. The instance is stopped. Starting it again starts it fresh. |

The snapshot is kept after a timeout, because the cause may be temporary. A snapshot that
`runsc` rejects would fail again on every start, so it is deleted.

For both failures:

1. `airuntime-operator` detects the failure and records it on the `AIRuntime` CR:

   ```yaml
   status:
     restore:
       snapshotId: <snapshot_id>
       result: Failed
       failureReason: restore_failed
   ```

2. `airuntime-operator` deletes the restore pod and its GPU claim, so the GPU is released,
   and sets the CR phase to `Stopped`.
3. On its next sync, `airuntime-service` sets the AIRuntime status to `Stopped`. Compute
   billing never started, because it starts only at `Running`.
4. `airuntime-service` updates the snapshot and removes `spec.restore` from the CR:
   - `restore_timeout`: the snapshot record stays `ready` and the S3 object is kept, so
     the next `POST /start` tries the restore again.
   - `restore_failed`: the snapshot record is set to `failed` with
     the error code in `failure_reason`, and the S3 object is deleted. The next
     `POST /start` starts fresh with its persistent volume.
5. `airuntime-service` sets the error message in `reason` and emails the user who resumed
   (`resumed_by`).
6. `airuntime-service` writes a `GPU Restore Failed` audit entry.
7. The message is cleared from `reason` after 1 hour, or earlier when the user starts the
   AIRuntime again.

The message is returned in the existing `reason` field, so `GET` and `List` show it with no
API change, and the console reads it from there:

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
CREATE TABLE airuntime_snapshots (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    airuntime_id UUID NOT NULL REFERENCES airuntimes(id) ON DELETE CASCADE,
    requested_by UUID NOT NULL,           -- user who sent POST /stop
    resumed_by UUID,                      -- user who sent POST /start, set on resume
    name VARCHAR(255) NOT NULL,
    snapshot_type VARCHAR(16) NOT NULL DEFAULT 'filesystem', -- filesystem (future: memory/full)
    status VARCHAR(16) NOT NULL,          -- pending, ready, failed
    failure_reason VARCHAR(64),           -- pause: checkpoint_failed, empty_capture, interrupted, store_failed, timeout, internal_error; resume: snapshot_unsupported, restore_failed, restore_timeout, snapshot_incompatible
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
| Restore failed, back to `Stopped` (S3 object deleted) | `9f1c...` | `a1b2...` | `5e7d...` | `7c2a...` | `snap-my-vllm-runtime-pause` | `filesystem` | `failed` | `restore_failed` | `s3://airuntime-snapshots/.../sj-9f1c.tar.zst` | 45.59 MB | `3a7bd3e2...` | `10:00:00` | `12:05:00` |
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
| Pause failed (any of the four pause failures) | `GPU Pause Failed` (new) | GPU instance (`<name>`) could not be paused: `<failure_reason>`. It is still running. |
| `POST /start` accepted | `GPU Started` (existing) | Started GPU instance (`<name>`) |
| Snapshot unavailable (`snapshot_not_found`, `snapshot_unsupported`, `snapshot_incompatible`) | `GPU Restore Failed` (new) | GPU instance (`<name>`) could not be restored from its snapshot: `<failure_reason>`. It started fresh with its persistent volume. |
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
