Source: https://adaptive-enforcement-lab.com/patterns/serializing-event-driven-collector-workflows-with-mutexes-and/


Serializing overlapping event-driven collector workflows with a namespace-scoped mutex paired with checksum-based work avoidance eliminates concurrent write races on shared artifact storage while keeping burst drain times predictable.

> **Verify single-producer ownership before using a namespace-scoped lock**
>
> A workflow mutex coordinates only runs managed by a single controller in one namespace.
> That scope closes write races only when the storage prefix is per-environment and one workflow template is its sole writer; any second writer under another namespace or controller bypasses the lock and reopens the race.
>

## Why Sync-Driven Collectors Race on Shared Storage

Event-driven collectors attached to cluster-wide GitOps sync triggers execute in overlapping bursts whenever multiple applications reconcile together. Live sync waves routinely launch three runs in a single minute or four runs within four minutes.

When overlapping runs publish to the same shared storage prefix, destructive replacement behavior in storage plugins causes concurrent writers to collide.
A plugin that recursively removes the target directory before writing new files triggers intermittent cleanup failures when another run is writing to that path.
Because the race depends on timing, one four-run burst can succeed completely while a three-run burst hours later loses a run.

## Serializing Bursts with a Namespace-Scoped Lock

Adding a namespace-scoped mutual-exclusion lock to the workflow template ensures only one collector writes to the environment's storage prefix at a time. Blocked runs queue and wait instead of failing, acquiring the lock sequentially as each holder finishes.

Serialization alone would build slow backlogs if every queued run repeated full rendering and downstream publication.
Pairing the lock with checksum-based work avoidance turns queued duplicates into cheap no-ops: once a waiting run acquires the lock against an unchanged cluster, it confirms the digest matches and exits without re-rendering.
At roughly ninety seconds per run, a four-deep burst drains in about six minutes without errors.

## Computing Stable Checksums Across Volatile Cluster State

Detecting inventory changes by diffing raw output bytes in an external wrapper is brittle. Instead, compute a stable, order-independent SHA-256 digest over the collected resources directly inside the collector, stripping volatile reconciliation metadata before hashing.

Validate exclusions empirically against a live cluster rather than guessing.
Two runs executed fifteen seconds apart against an unchanged cluster disagreed on sixty percent of assets before excluding per-run capture timestamps, cluster revision numbers, specification-change counters, server-side field-ownership records, and live runtime state blocks.

Handle each baseline condition explicitly so errors never degrade into silent fallbacks:

| Baseline Condition | Expected Behavior | Rationale |
| :--- | :--- | :--- |
| Prior digest absent | Treat estate as changed and render | Supports an environment's first run cleanly |
| Prior digest matches current digest | Skip rendering and succeed | Turns duplicate sync runs into cheap no-ops |
| Prior digest differs | Render output and publish updates | Captures genuine inventory changes |
| Prior digest malformed | Fail loudly during baseline comparison | Prevents silent fallback from hiding corruption |
| Zero assets collected | Refuse publication and fail | Preserves the non-empty inventory invariant |

Provide an override option so operators can force re-rendering when needed, while continuing to publish the raw collection snapshot even when rendering is skipped.

## Aligning Comparison with Workflow Artifact Staging

In Argo Workflows, automatic input-artifact staging mounts declared inputs into the step's main container and staging sidecar, never into user-defined init containers.
Referencing the engine's synthesized input volume manually from an init container fails validation because that volume is created only for the main container.

> **Compare digests in the main container, not an init container**
>
> If the collection binary runs as an init container and tries to read a fetched prior digest, it never sees the downloaded file; back-to-back runs with identical digests both report changes.
> Have the init container collect resources and write the current digest, and move baseline comparison into the main rendering container where input artifacts mount automatically.
>

Mark both the prior-digest input and rendered-report output as optional so first runs and unchanged runs succeed cleanly. Treat an empty file or placeholder directory at the baseline path as no baseline to handle Kubernetes mount edge cases.

Where storage contracts require a standalone file for the asset stream, publish two file-mode artifacts: the asset stream at its contracted key and a checksum sidecar at a stable key for the next run to fetch.
For directory-mode reports, match the local output directory's final path name to the destination key's final segment to avoid nested-path bugs.

## Gating Downstream Dispatch on an Explicit Change Verdict

Downstream consumers, such as a build baking the latest report into a container image, should not infer changes from whether an output directory is empty. Have the rendering stage write a literal boolean verdict to disk and expose it as a step output parameter.

Write the verdict on both branches, writing it only after rendering succeeds on the changed path so partial runs never trigger consumers. Default the parameter to negative when the file is absent: a missing file means the step crashed before deciding, and crashed runs must not dispatch rebuilds.

When downstream work needs credentials held in a platform namespace, create a workflow in that target namespace using narrow cross-namespace RBAC owned by the collector's chart rather than copying secrets or maintaining a central caller registry.

## Tightening Retention and Hygiene for High-Frequency Runs

Cluster-wide sync triggers fire frequently and most runs skip rendering, so omitting retention lets admission policies inject long defaults like twelve-hour retention and delayed pod deletion. Those defaults leave hours of skipped runs in Kubernetes state storage.

Declare tight retention on the template: sixty seconds on success, one hour on failure, and immediate pod cleanup on success. Declare retention and pod cleanup together so strict policies do not reject partial declarations, while leaving artifact cleanup disabled on persisted outputs.

Declare trigger parameters with defaults so manual submissions validate overrides while standalone runs need no flags, and keep inline comments brief by moving full rationale into operator documentation.
