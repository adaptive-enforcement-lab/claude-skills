Source: https://adaptive-enforcement-lab.com/patterns/composite-map-keys-and-decoupled-mismatch-observability/


Keying cross-environment inventory maps by application name alone merges resources backed by different charts into a single bucket, forcing downstream logic into scattered comparison guards and non-deterministic map scans.
Promoting the secondary chart identity into a composite map key at construction time enforces separation structurally while isolating cross-chart reporting into a decoupled observability pass.
For the data-model change on its own, see [Using Composite Keys for Reliable Application Identification](../using-composite-keys-for-reliable-application-identification/index.md); this page covers what replaces the guards.

> **Tactical guards create silent fail-closed paths**
>
> Rejecting cross-chart pairings at comparison sites stops invalid promotions, but without dedicated reporting, zero promotable candidates looks identical whether an environment is genuinely at parity or silently skipped due to a diverged chart identity.
>

## Recognizing Name-Only Keying Failures

Inventory builders that group environment state solely by managed application name assume every environment runs the same underlying chart for that name.
During a chart migration, such as moving an application from a shared generic chart to a dedicated native chart, production often retains the legacy chart while lower environments run the new one.

Merging both streams into one environment map creates two linked defects:

- **Cross-variant promotion collisions**: Candidate selectors compare unrelated version histories from different charts across environments and propose invalid upgrades.
- **Non-deterministic identity scans**: Helpers such as version resolvers lack a reliable chart identity for the bucket and fall back to scanning the environment map for the first non-empty chart.
  Under randomized map iteration, the returned chart varies between runs, hiding the same collision class as a latent bug.

Patching every candidate evaluation path with comparison-site guards stops immediate bad matches, but every new consumer must remember to repeat the check.

## Choosing What Belongs in the Composite Key

A composite key should capture only the attributes that define true resource equivalence, excluding transient transport or registry metadata.

| Design Option | Cross-Chart Isolation | Chart Identity Lookup | Operational Trade-off |
| --- | --- | --- | --- |
| Name-only key with comparison guards | Enforced piecemeal at each call site | Non-deterministic scan across environments | New paths can miss guards; parity and skips conflate |
| Composite key (name + chart) | Enforced by construction per bucket | Deterministic direct read from loop key | Requires a flattening helper for name-only views |
| Over-specified key (name + chart + repository URL) | Over-segmented during registry moves | Deterministic direct read from loop key | Same chart splits across buckets when repository URLs differ |

Deliberately exclude chart repository URLs from the key and from mismatch checks.
During migrations from a legacy chart repository to an OCI registry, the same chart legitimately carries different repository URLs across environments for an extended period; keying on repository URL treats valid promotions as mismatches.

## Enforcing Separation at Construction Time

Move invariant enforcement from downstream call sites into the inventory data model itself:

1. **Introduce a composite key struct**: Replace the plain string key on the inventory map with a two-field struct that holds the application name and the chart name. Update every builder that constructs the map, whatever its input source, to index entries by both fields.
2. **Delete unreachable comparison guards**: Once a same-named application split across two charts lands in two separate buckets, every entry inside a single bucket shares one chart identity by construction.
   Remove the ad hoc chart-equality guards from all candidate evaluation paths rather than keeping dead defensive code.
3. **Eliminate fallback map scans**: Remove helpers that iterate over environment maps to infer a chart name. Read chart identity directly from the iteration key and pass it explicitly into version resolvers and downstream evaluators.

## Isolating Mismatch Reporting as an Observability Pass

When composite keys prevent candidate selection from ever comparing across buckets, any mismatch tracking previously attached to comparison-site guards disappears unless extracted deliberately.

Replace inline mismatch accumulation with a standalone, observability-only pass that inspects the constructed inventory map for application names present under multiple chart keys across environments.
Candidate selection stays strictly within single-chart buckets, while the observability pass emits a warning log per divergence and surfaces mismatch state for run metrics.
Separating detection from selection means reporting changes cannot alter promotion decisions and selection refactors cannot silently blind monitoring.

## Fitting Mismatch Signals into Existing Metrics

Reporting mismatches through a brand-new metric series (such as a standalone mismatch counter) leaves the signal invisible on existing monitoring dashboards until panels are wired manually.
Prefer extending the existing run-count metric with a dedicated outcome label value (`outcome="identity_mismatch"`), reusing the labels the success path already sets, filled from the first detected mismatch.

Set `outcome="identity_mismatch"` only when the run finds no promotable candidate across any other application. A chart divergence on one application must not mask a legitimate promotion candidate on another, nor unconditionally overwrite a parity outcome when other evaluations succeeded.

> **Check dashboard filter semantics before adding outcome labels**
>
> Verify that error scorecards filter by exact match (`outcome="error"`) rather than excluding known success outcomes.
> With exact-match error tiles and an unfiltered outcome-distribution panel, adding `outcome="identity_mismatch"` surfaces immediately in the run mix without triggering false error alerts.
>

## Supporting Name-Only Consumers with Lossless Flattening

Not all consumers operate on chart-scoped buckets. Drift checks, inventory reports and reverse lookups often key by application name alone.

Expose a dedicated flattening helper on the composite-keyed map that projects name-and-chart entries into a per-name environment map on demand.
This projection is lossless only when a specific domain invariant holds: a single named application exists in at most one chart per environment.
Document that invariant on the helper; if the system ever allows two charts under the same application name within the same environment, name-only consumers must disambiguate explicitly instead of flattening.
