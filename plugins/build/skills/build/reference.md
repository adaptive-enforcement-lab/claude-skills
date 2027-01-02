# Build — Full Reference

Generated from adaptive-enforcement-lab.com. For a scannable index with links to the live docs, see SKILL.md in this skill.

## Overview

Development tools and release processes.

> **Build with Intent**
>
>
> Building secure, tested, versioned software requires more than writing code. It requires **architecture**, **testing discipline**, **release automation**, and **documentation workflows** that scale from prototype to production.
>

### Overview

This section covers the development practices, tooling choices, and automation patterns that turn code into deployable, documented, versioned artifacts.

### What You'll Find Here

**[Go CLI Architecture](go-cli-architecture/index.md)**: Production-grade Go CLIs with Kubernetes integration, testing, and packaging (21 pages)

**[Coverage Patterns](coverage-patterns/coverage-patterns.md)**: Testing strategies and coverage enforcement without slowing development

**[Release Pipelines](release-pipelines/index.md)**: Automated releases with Release Please for conventional commits and semantic versioning (8 pages)

**[Versioned Documentation](versioned-docs/index.md)**: Multi-version docs with Mike to prevent user confusion

**[Documentation as Skills](documentation-as-skills/index.md)**: Compile documentation into Claude Code skills so patterns reach engineers inside the agent (5 pages)

### Integration with Secure and Enforce

Build processes integrate with security and enforcement:

1. **Build artifacts** (Build) → **Scan for vulnerabilities** ([Secure](../secure/index.md)) → **Block vulnerable images** ([Enforce](../enforce/index.md))
2. **Run tests** (Build) → **Enforce coverage** ([Enforce](../enforce/index.md)) → **Gate PR merge** ([Enforce](../enforce/index.md))
3. **Generate SBOM** ([Secure](../secure/index.md)) → **Attach to release** (Build) → **Require in deployment** ([Enforce](../enforce/index.md))
4. **Create release** (Build) → **Generate SLSA provenance** ([Enforce](../enforce/index.md)) → **Verify in deployment** ([Enforce](../enforce/index.md))

### Development Workflow

Typical development flow using these patterns:

```mermaid
graph TB
    subgraph dev[Development]
        A[Write Code]
        B[Pre-commit Hooks]
        C[Commit]
        D[Push to PR]
    end

    subgraph ci[CI Validation]
        E[Tests + Coverage]
        F[Security Scan]
        G[Status Checks Pass]
        H[Peer Review]
    end

    subgraph release[Release Automation]
        I[Merge to Main]
        J[Release Please PR]
        K[Merge Release PR]
        L[GitHub Release]
    end

    subgraph deploy[Deployment]
        M[Deploy Artifacts]
    end

    A --> B --> C --> D
    D --> E --> F --> G --> H
    H --> I
    I --> J --> K --> L
    L --> M

    %% Ghostty Hardcore Theme
    style A fill:#5e7175,color:#f8f8f3
    style B fill:#65d9ef,color:#1b1d1e
    style C fill:#a7e22e,color:#1b1d1e
    style D fill:#fd971e,color:#1b1d1e
    style E fill:#65d9ef,color:#1b1d1e
    style F fill:#f92572,color:#1b1d1e
    style G fill:#a7e22e,color:#1b1d1e
    style H fill:#fd971e,color:#1b1d1e
    style I fill:#a7e22e,color:#1b1d1e
    style J fill:#65d9ef,color:#1b1d1e
    style K fill:#fd971e,color:#1b1d1e
    style L fill:#9e6ffe,color:#1b1d1e
    style M fill:#f92572,color:#1b1d1e

```

### Related Content

- [Secure](../secure/index.md): Security scanning and SBOM generation
- [Enforce](../enforce/index.md): Testing enforcement and compliance
- [Patterns](../patterns/index.md): CI/CD patterns and architecture

### Tags

Browse all content tagged with ci-cd, automation, testing, and go on the [Tags](../tags.md) page.

## Consolidating Automated Dependency Updates

Merge automated dependency update PRs into…

Dependency bots open a lot of small pull requests. Left unchecked, they flood CI/CD with individual runs and stack merge conflicts onto shared manifest files. Consolidating multiple updates into one change stream cuts that churn, speeds up review, and keeps the dependency graph stable.

> **Beware of Blind Merges**
>
> Merging multiple dependency update branches without thorough conflict resolution or testing can introduce subtle breaking changes or unintended version regressions, leading to build failures or runtime errors. Always validate the consolidated state.
>

#### The Challenge of Automated Updates

Automated dependency management systems frequently propose individual updates for each dependency or small groups of related dependencies. While beneficial for timely patching and security, this can lead to:

*   **Excessive Pull Requests (PRs):** A high volume of small PRs can overwhelm development teams and CI/CD systems.
*   **Merge Conflicts:** Concurrent updates to shared dependency manifest files (e.g., `go.mod`, `package.json`, `pom.xml`) inevitably lead to conflicts, especially if multiple bots or developers are active.
*   **Inconsistent Graphs:** Independent updates might resolve to different versions of transitive dependencies, leading to an inconsistent dependency graph across different branches or environments if not carefully managed.

##### Strategies for Consolidation

Effective consolidation combines several pending updates into one comprehensive change.

###### Batching Policies

Instead of processing every automated update individually, consider policies for grouping:

| Policy             | Description                                                                                             | Use Case                                                                |
| :----------------- | :------------------------------------------------------------------------------------------------------ | :---------------------------------------------------------------------- |
| **Weekly/Bi-Weekly** | Group all non-critical updates into one consolidated PR.          | General dependency maintenance, reducing PR noise.                      |
| **Major/Minor/Patch** | Batch updates based on update type or impact. | Managing risk exposure, easier review of breaking changes.              |
| **Ecosystem-Specific** | Group updates for a particular dependency management tool or system.                                         | Targeted testing, simplifying validation for specific components.       |

Renovate and Dependabot both support native grouping. Configure the bot to open one PR per batch instead of one per dependency:

```json5 title="renovate.json5"
{
  extends: ["config:recommended"],
  packageRules: [
    {
      // Batch every non-breaking update into a single weekly PR
      groupName: "all non-major dependencies",
      matchUpdateTypes: ["minor", "patch"],
      schedule: ["before 6am on monday"],
    },
    {
      // Keep one ecosystem isolated for targeted testing
      groupName: "go dependencies",
      matchManagers: ["gomod"],
      groupSlug: "go-deps",
    },
  ],
  prConcurrentLimit: 5,
  prHourlyLimit: 2,
}
```

Dependabot's equivalent lives in `dependabot.yml`, using `groups` instead of `packageRules`:

```yaml title=".github/dependabot.yml"
version: 2
updates:
  - package-ecosystem: "gomod"
    directory: "/"
    schedule:
      interval: "weekly"
    groups:
      go-dependencies:
        patterns:
          - "*"
```

###### Manual Consolidation Workflow

When an automated system doesn't batch well enough, run a manual workflow:

1.  **Identify Candidates:** Review pending automated dependency update branches.
2.  **Establish a Base Branch:** Create a new feature branch from your main development branch.
3.  **Cherry-Pick or Rebase:**
    *   **Cherry-picking:** Selectively apply commits from individual update branches onto your consolidation branch. This offers fine-grained control but might require more conflict resolution.
    *   **Rebasing:** Rebase individual update branches onto the consolidation branch sequentially. This can help surface conflicts incrementally.
4.  **Merge into Consolidation Branch:** Alternatively, if individual updates are already reviewed/approved, merge them sequentially into a single consolidation branch.
5.  **Perform Conflict Resolution:** Address any merge conflicts that arise during the consolidation process.

##### Resolving Conflicts in Consolidated Updates

Conflicts in dependency manifests are common. A systematic approach is vital.

###### Prioritizing Versions

When multiple updates suggest different versions for the same dependency, establish a clear prioritization rule:

*   **Highest Version First:** Accept the highest proposed version across all conflicting updates. This keeps the codebase on the latest fixes and features.
*   **Stable Version Preference:** For critical dependencies, prefer the most stable version, even if a higher, less tested version is available.
*   **Explicit Override:** In complex scenarios, manually specify the desired version based on project requirements or known compatibility.

###### Tool-Assisted Resolution

After combining changes, run the ecosystem's own tooling to regenerate lock files and validate the graph. For a Go project merging several update branches into one consolidation branch:

```bash
git checkout consolidate/deps-2026-08-22
git merge --no-ff renovate/go-mod-updates

### go.mod/go.sum conflicts don't resolve cleanly by hand;
### regenerate them from the merged require directives instead
go mod tidy
go mod verify

### Confirm the resolved graph actually builds and passes tests
go build ./...
go test ./...

git add go.mod go.sum
git commit -m "chore: resolve dependency conflicts after consolidation"
```

The same pattern applies to other ecosystems: `npm install` (or `npm ci` against a merged `package.json`) regenerates `package-lock.json`, and `mvn dependency:tree` surfaces conflicting transitive versions in a Maven project before you run the build.

##### Maintaining a Consistent Dependency Graph

After consolidation, verify the integrity of your dependency graph.

1.  **Re-evaluate Transitive Dependencies:** Ensure that accepting a new direct dependency version doesn't inadvertently introduce incompatible transitive dependencies.
2.  **Full Build and Test Cycle:** Run the full build and test suite to catch regressions from the consolidated updates.
3.  **Static Analysis and Linting:** Run static analysis and linting to catch code changes the updated dependencies require.

---

#### See Also

*   [Change Detection](../release-pipelines/change-detection.md): Dependency-update PRs are exactly the kind of change that triggers (or should skip) cascade rebuilds. Map manifest files into your change-detection categories so a consolidated update PR only rebuilds what it actually touches.

## Correctly Handling Boolean Inputs in CI/CD Workflows

Explicitly typed boolean inputs in CI/CD…

Correctly handling boolean type inputs in CI/CD workflows prevents silent deployment
failures and ensures consistent release processes. A common mistake is to treat a
boolean input as a string, leading to logic that always evaluates to false and jobs
that are skipped without error, masking a problem until it surfaces as a visible failure
in a downstream environment.

!!!warning "The Danger of Inconsistent Comparisons"
    Mixing comparison styles for the same input within a single workflow file is a
    significant risk. This often leads to situations where a condition evaluates
    correctly in one part of the file but fails silently in another, creating subtle
    bugs that are difficult to trace.

#### The Anatomy of a Silent Failure

A silent failure occurs when a CI/CD job is skipped, but the overall workflow reports
success. This can happen when a conditional check is based on a boolean input that is
incorrectly evaluated. For instance, a job designed to publish a new version of a
component might be skipped because the CI/CD system does not recognize the boolean
`true` input as a trigger. The workflow completes with a green checkmark, but the new
version is never published. This discrepancy only becomes apparent later, when a
downstream system that depends on the new version fails, or when an environment is
found to be running a stale version of the component. This creates a gap between the
intended state (a new version is released) and the actual state (the old version
remains), leading to confusion and delays.

#### Root Cause: Type Mismatches in Workflow Inputs

The root of this problem lies in a type mismatch. When a CI/CD system's workflow
declares an input with `type: boolean`, the value passed to that input is a true
boolean, not a string. However, it is a common pattern to compare this input to the
string `'true'`. This comparison will always fail, because a boolean `true` is not
equal to the string `'true'`. The consequence is that any logic gated by this
comparison will never execute. This is a subtle but critical distinction that is often
overlooked, especially in complex workflows with many inputs and conditions.

#### The Three Contexts of Input Evaluation

The correct way to evaluate a boolean input depends on the context in which it is being
used. There are three common contexts for evaluating inputs in CI/CD workflows, and each
requires a different approach:

| Context | Example | Explanation |
|---|---|---|
| Direct expression | `inputs.my_boolean == true` | Here, the input is treated as its declared type: a boolean. This is the most direct and least error-prone method when the input is known to be a boolean. |
| Event context | `github.event.inputs.my_boolean == 'true'` | In this context, all inputs are treated as strings. Therefore, the comparison must be against the string `'true'`. |
| `run` block | `[ "${{ inputs.my_boolean }}" == "true" ]` | Inside a `run` block, inputs are rendered as text before the script is executed. The shell then performs the comparison, which should be a string comparison. |

Understanding these contexts and using the correct comparison method for each is crucial
for writing robust and reliable CI/CD workflows.

#### A Tale of Two Comparisons

A real-world example from a production system illustrates this problem perfectly. A
single workflow file contained two different comparisons for the same boolean input,
`helm_is_release`. In one part of the file, the input was correctly compared as a
boolean: `inputs.helm_is_release == true`. In another part of the file, it was
incorrectly compared as a string: `inputs.helm_is_release == 'true'`. The latter
comparison always failed, causing the chart publication job to be skipped silently. The
error was only discovered when a new version of a component that was tagged and released
was never pushed to the component registry, causing a deployment failure in a downstream
environment.

#### How to Standardize Boolean Handling

To prevent these issues, it is essential to standardize the handling of boolean inputs
in CI/CD workflows. The following practices are recommended:

*   **Always declare boolean inputs with `type: boolean`**. This makes the intent clear
    and allows the CI/CD system to perform type checking.
*   **Use the correct comparison method for the context**. Refer to the table above to
    determine the correct method for each situation.
*   **Avoid mixed comparison styles**. Inconsistent comparisons for the same input
    within a single file or across related workflows are a major source of errors.
*   **Audit existing workflows**. Periodically review existing workflows to identify and
    correct any instances of incorrect boolean handling.

#### Auditing Your Workflows

To find these silent time bombs in your own codebase, search for patterns where a
boolean input is compared to a string. For example, you could search for the string
`== 'true'` in your workflow files and then check the declaration of the input being
compared. If the input is declared as a boolean, the comparison is incorrect and should
be changed. Automated linting tools can also be configured to flag these issues,
providing an extra layer of protection against this common pitfall.

## Documentation as Skills

Compile MkDocs documentation into Claude Code…

Compile a documentation site into Claude Code skills, so the same markdown that renders a page also ships as a capability the agent loads at authoring time.

> **One Source, Two Delivery Mechanisms**
>
>
> Documentation is **pull**. It waits to be searched for. Skills are **push**. They arrive when the agent needs them. Generating the second from the first means the two cannot drift, because they are the same artifact.
>

#### Why It Matters

Engineering knowledge that lives only on a documentation site competes with whatever an AI agent produces from general training data.

The agent answers in seconds without leaving the editor. The docs require someone to feel uncertain, go looking, and read. In that race, correct-but-unread documentation loses.

Compiling docs into skills removes the race. The patterns are present in the agent's context when code is written, carrying the specific decisions a team has already made rather than a plausible generic default.

The trade-off is that generated skills are only as good as their source. A vague page compiles into a vague skill, delivered with more authority and less friction than the page had. This pipeline is a multiplier on documentation quality, not a substitute for it.

#### Prerequisites

- A documentation tree with consistent structure, since this pipeline keys on `index.md` files and YAML frontmatter
- YAML frontmatter carrying at minimum `title` and `description` on every page intended to become a skill
- Go 1.26 or later to build the generator
- A GitHub App (or equivalent machine identity) if regeneration runs in CI and must open pull requests

#### Key Principles

**One document, one skill.** Each `index.md` under a mapped category directory becomes exactly one skill. Sibling pages are supporting material, not separate skills. This keeps the skill count proportional to concepts rather than files.

**Frontmatter is the routing contract.** The `description` field is the only text the agent sees when deciding whether a skill applies. It is copied verbatim into the generated skill, which makes it the highest-leverage field in the entire source document.

**Structure carries meaning.** Section headings are matched against known component buckets: prerequisites, implementation, anti-patterns, troubleshooting. Documents written with conventional headings extract cleanly; documents with idiosyncratic ones produce thin skills.

**Generation is idempotent.** Running the generator twice against unchanged docs produces byte-identical output. This makes work avoidance in CI trivial: if `git status` is clean, there is nothing to publish.

**Validation is advisory, not blocking.** A skill that fails validation is still written, and the finding is surfaced. Generation of 116 good skills should not be blocked by one document with a short description.

#### Implementation

The pipeline has four stages. Each is documented in detail on its own page.

```mermaid
graph LR
    A[docs/**/index.md] --> B[Parse frontmatter<br/>+ sections]
    B --> C[Map to skill<br/>components]
    C --> D[Validate]
    D --> E[Render SKILL.md<br/>+ side files]
    E --> F[Write marketplace<br/>+ plugin manifests]
```

**[Extraction Pipeline](extraction-pipeline.md)**: How documents are discovered, which are skipped, and how a path becomes a plugin and skill name.

**[Skill Anatomy](skill-anatomy.md)**: What a generated skill directory contains, how section mapping works, and the thresholds that decide which optional files appear.

**[Marketplace and Versioning](marketplace-versioning.md)**: How plugin manifests and the marketplace catalog are generated, and how release-please drives version numbers.

**[CI Automation](ci-automation.md)**: Triggering regeneration from a documentation change, authenticating with a GitHub App, and the commit-versus-PR decision.

#### When to Apply

| Situation | Use this pattern? |
| --- | --- |
| Documentation already structured with consistent frontmatter | **Yes**, extraction is nearly free |
| Patterns are team-specific and differ from general practice | **Yes**, this is the highest-value case |
| Documentation is prose-heavy with few conventional headings | **Restructure first**, or extraction will produce thin skills |
| Content changes several times per day | **Reconsider**, since regeneration churn may outweigh benefit |
| Fewer than roughly ten documents | **No**, hand-author the skills instead |

#### Anti-Patterns

**Hand-editing generated skills.** Any change to a file under the generated plugin tree is destroyed on the next run. Fix the source document instead. Marking the output directory as generated in code review tooling prevents well-meaning edits.

**Skipping the description field.** A missing or vague `description` produces a skill the agent cannot route to. It will exist, consume space in the catalog, and never load.

**Blocking generation on validation failure.** One malformed document should never prevent the other hundred-plus skills from publishing. Report findings, write the output, fix the source.

**Treating skill count as a quality metric.** More skills is not better. Skills that never load are noise; the number worth tracking is how often each one is actually used.

---

**Related:** [Release Pipelines](../release-pipelines/index.md) · [Versioned Documentation](../versioned-docs/index.md) · [Go CLI Architecture](../go-cli-architecture/index.md)

## Go CLI Architecture

Build Kubernetes-native CLIs in Go with…

Build orchestration CLIs in Go for Kubernetes-native automation.

This guide covers the meta-architecture for building custom CLIs that integrate with Kubernetes and workflow engines. These patterns apply whether you're building deployment tools, cache managers, or any automation that needs to interact with cluster resources.

---

#### When to Use Go CLIs

> **Go vs Shell Scripts**
>
>
> Start with shell scripts for prototyping. Graduate to Go when you need type safety, testability, or complex orchestration logic.
>

**Use Go when you need:**

- Direct Kubernetes API access with type-safe clients
- Complex orchestration logic across multiple resources
- Reusable tooling packaged as container images
- Performance-critical operations (milliseconds matter)
- Long-running controllers or operators

**Use shell scripts when you need:**

- Simple glue logic between existing tools
- Quick prototypes or one-off operations
- kubectl-based workflows without custom logic
- CI/CD steps that primarily call other CLIs

---

#### Architecture Overview

```mermaid
graph TB
    subgraph CLI["CLI Layer"]
        Root[root.go<br/>Cobra Root Command]
        Orch[orchestrate.go<br/>Workflow Entry Point]
        Sub1[check.go<br/>Subcommand]
        Sub2[rebuild.go<br/>Subcommand]
        Sub3[select.go<br/>Subcommand]
    end

    subgraph Pkg["Business Logic Layer"]
        Cache[pkg/cache<br/>Cache Management]
        K8s[pkg/k8s<br/>Client Wrapper]
        Selector[pkg/selector<br/>Business Logic]
        Restarter[pkg/restarter<br/>Deployment Logic]
    end

    subgraph External["External Systems"]
        API[Kubernetes API]
        Argo[Argo Workflows]
        Store[Cache Store]
    end

    Root --> Orch
    Orch --> Sub1
    Orch --> Sub2
    Orch --> Sub3
    Sub1 --> Cache
    Sub2 --> Cache
    Sub3 --> Selector
    Selector --> Restarter
    Cache --> K8s
    Selector --> K8s
    Restarter --> K8s
    K8s --> API
    K8s --> Argo
    Cache --> Store

    %% CLI Layer nodes - cyan

    %% Ghostty Hardcore Theme
    style Root fill:#65d9ef,color:#1b1d1e
    style Orch fill:#65d9ef,color:#1b1d1e
    style Sub1 fill:#65d9ef,color:#1b1d1e
    style Sub2 fill:#65d9ef,color:#1b1d1e
    style Sub3 fill:#65d9ef,color:#1b1d1e

    %% Business Logic Layer nodes - green
    style Cache fill:#a7e22e,color:#1b1d1e
    style K8s fill:#a7e22e,color:#1b1d1e
    style Selector fill:#a7e22e,color:#1b1d1e
    style Restarter fill:#a7e22e,color:#1b1d1e

    %% External Systems nodes - purple
    style API fill:#9e6ffe,color:#1b1d1e
    style Argo fill:#9e6ffe,color:#1b1d1e
    style Store fill:#9e6ffe,color:#1b1d1e

```

---

#### Guide Contents

<div class="grid cards" markdown>

-   :material-hammer-wrench:{ .lg .middle } **Framework Selection**

    ---

    Choose between Cobra, urfave/cli, and Kong. Configuration with Viper.

    [:octicons-arrow-right-24: Framework Selection](framework-selection/index.md)

-   :material-kubernetes:{ .lg .middle } **Kubernetes Integration**

    ---

    client-go patterns, in-cluster config, RBAC, and context handling.

    [:octicons-arrow-right-24: Kubernetes Integration](kubernetes-integration/index.md)

-   :material-source-branch:{ .lg .middle } **Command Architecture**

    ---

    Orchestrator pattern, subcommand design, and error handling.

    [:octicons-arrow-right-24: Command Architecture](command-architecture/index.md)

-   :material-package-variant:{ .lg .middle } **Packaging**

    ---

    Multi-stage builds, minimal images, Helm integration.

    [:octicons-arrow-right-24: Packaging](packaging/index.md)

-   :material-test-tube:{ .lg .middle } **Testing Strategies**

    ---

    Fake clients, integration testing, E2E in CI/CD.

    [:octicons-arrow-right-24: Testing](testing/index.md)

</div>

---

#### Example Project Structure

```text
myctl/
├── cmd/
│   ├── root.go           # Cobra root command, global flags
│   ├── orchestrate.go    # Main workflow orchestrator
│   ├── check.go          # Cache check command
│   ├── rebuild.go        # Cache rebuild command
│   └── select.go         # Deployment selector
├── pkg/
│   ├── cache/            # Cache management logic
│   │   ├── cache.go
│   │   └── cache_test.go
│   ├── k8s/              # Kubernetes client wrapper
│   │   ├── client.go
│   │   └── client_test.go
│   ├── selector/         # Business logic
│   │   ├── selector.go
│   │   └── selector_test.go
│   └── restarter/        # Deployment restart logic
│       ├── restarter.go
│       └── restarter_test.go
├── Dockerfile
├── go.mod
├── go.sum
└── main.go               # Entry point
```

---

#### Key Design Principles

| Principle | Description |
| ----------- | ------------- |
| **[Separation of concerns](../../patterns/architecture/separation-of-concerns/index.md)** | Commands handle CLI logic; `pkg/` handles business logic |
| **[Testable by default](testing/index.md)** | Interfaces for external dependencies enable fake clients |
| **[Fail fast](../../patterns/error-handling/fail-fast/index.md)** | Validate configuration and connectivity before operations |
| **[Structured output](command-architecture/io-contracts.md)** | JSON output for machine consumption, human-friendly by default |
| **[Graceful degradation](../../patterns/error-handling/graceful-degradation/index.md)** | Clear error messages with actionable context |

---

*Building CLIs that operators trust.*

### Command Architecture

Design command structures that are intuitive, composable, and maintainable.

> **Design Philosophy**
>
> Commands should work both independently and as part of larger workflows. The orchestrator coordinates; individual commands do the work.
>

---

#### Overview

A well-designed CLI has commands that work both independently and as part of larger workflows. This section covers:

- **[Orchestrator Pattern](orchestrator-pattern.md)** - Coordinate multi-step workflows
- **[Subcommand Design](subcommand-design.md)** - Build independently useful commands
- **[Input/Output Contracts](io-contracts.md)** - Design for pipelines and automation
- **[Error Messages for AI Agents](error-messages-for-ai-agents.md)** - Output that agents fix correctly

---

#### The Orchestrator Pattern

For complex workflows, use a single entry point that coordinates subcommands:

```mermaid
graph LR
    Start[Start] --> Check[check]
    Check -->|Cache Valid| Skip[Skip Rebuild]
    Check -->|Cache Invalid| Rebuild[rebuild]
    Rebuild --> Select[select]
    Select --> Restart[restart]
    Restart --> Done[Done]
    Skip --> Done

    %% Ghostty Hardcore Theme
    style Start fill:#5e7175,color:#f8f8f3
    style Check fill:#fd971e,color:#1b1d1e
    style Skip fill:#65d9ef,color:#1b1d1e
    style Rebuild fill:#65d9ef,color:#1b1d1e
    style Select fill:#65d9ef,color:#1b1d1e
    style Restart fill:#65d9ef,color:#1b1d1e
    style Done fill:#a7e22e,color:#1b1d1e

```

---

#### Command Hierarchy

```text
myctl
├── orchestrate          # Main workflow
├── check                # Cache status
├── rebuild              # Force cache rebuild
├── select               # List deployments
├── restart              # Restart deployments
├── version              # Show version info
└── completion           # Shell completion scripts
    ├── bash
    ├── zsh
    └── fish
```

---

#### Best Practices

| Practice | Description |
| ---------- | ------------- |
| **Flat hierarchy** | Avoid deeply nested subcommands (max 2 levels) |
| **Verb-noun ordering** | `myctl restart deployment` not `myctl deployment restart` |
| **Consistent flags** | Use same flag names across commands |
| **Hidden internal commands** | Mark debugging commands as hidden |
| **Exit codes** | Use consistent exit codes (0=success, 1=failure, 2=usage error) |

---

*Design commands for both humans and scripts.*

### Common Operations

Implement common Kubernetes operations in your CLI.

> **Idiomatic Kubernetes**
>
> Use label selectors for filtering, strategic merge patches for updates, and proper error handling with `apierrors.IsNotFound()`.
>

---

#### Overview

A well-designed Kubernetes CLI provides idiomatic operations that work consistently across resource types. This section covers:

- **[List Resources](list-resources.md)** - Query resources with label selectors
- **[Rollout Restart](rollout-restart.md)** - Trigger rolling restarts without downtime
- **[ConfigMap Operations](configmap-operations.md)** - Store and retrieve configuration data
- **[Watch Resources](watch-resources.md)** - React to real-time resource changes

---

#### Operation Patterns

```mermaid
graph TB
    CLI[CLI Command] --> List[List Resources]
    CLI --> Mutate[Mutate Resources]
    CLI --> Watch[Watch Changes]

    List --> Filter[Label Selectors]
    Mutate --> Patch[Strategic Merge Patch]
    Mutate --> Create[Get-or-Create]
    Watch --> Events[Event Stream]

    %% Ghostty Hardcore Theme
    style CLI fill:#65d9ef,color:#1b1d1e
    style List fill:#a7e22e,color:#1b1d1e
    style Mutate fill:#fd971e,color:#1b1d1e
    style Watch fill:#9e6ffe,color:#1b1d1e
    style Filter fill:#5e7175,color:#f8f8f3
    style Patch fill:#5e7175,color:#f8f8f3
    style Create fill:#5e7175,color:#f8f8f3
    style Events fill:#5e7175,color:#f8f8f3

```

---

#### Best Practices

| Practice | Description |
| ---------- | ------------- |
| **Use label selectors** | Filter resources server-side, not client-side |
| **Prefer patches over updates** | Patches are safer for concurrent modifications |
| **Use strategic merge patches** | Kubernetes-native patch format for resources |
| **Handle not found errors** | Check `apierrors.IsNotFound(err)` before creating |
| **Respect resource versions** | Use optimistic concurrency for updates |

---

*Use the Kubernetes API idiomatically: label selectors, patches, and proper error handling.*

### Framework Selection

Choose the right CLI framework and configuration approach for your Go CLI.

---

#### Overview

Building a Kubernetes-native CLI requires thoughtful framework selection. The right choice depends on your complexity needs, ecosystem alignment, and team preferences.

This section covers:

- **[CLI Frameworks](cli-frameworks.md)** - Cobra, urfave/cli, and Kong compared
- **[Configuration with Viper](viper-configuration.md)** - Layered configuration management

---

#### Quick Recommendation

> **Default Choice**
>
>
> For Kubernetes-native CLIs, use **Cobra + Viper**. It powers kubectl, docker, gh, and most ecosystem tools. Your users already know the patterns.
>

| Need | Recommendation |
| ------ | ---------------- |
| Kubernetes ecosystem CLI | **Cobra** + Viper |
| Simple utility | **urfave/cli** |
| Type-safe struct definitions | **Kong** |

---

#### Decision Matrix

| Criteria | Cobra | urfave/cli | Kong |
| ---------- | ------- | ------------ | ------ |
| Ecosystem maturity | High | Medium | Growing |
| Learning curve | Medium | Low | Low |
| Type safety | Low | Low | High |
| Kubernetes alignment | High | Medium | Medium |
| Configuration integration | Excellent (Viper) | Good | Good |
| Shell completion | Built-in | Plugin | Built-in |
| Nested subcommands | Excellent | Good | Good |

---

*Choose tools that match kubectl conventions. Your users already know them.*

### Kubernetes Integration

Integrate your Go CLI with Kubernetes using client-go.

> **Universal Client**
>
> Build clients that work everywhere: developer laptops, CI runners, and cluster pods. Automatic config detection handles the differences.
>

---

#### Overview

A well-designed Kubernetes CLI works seamlessly both on developer laptops and inside cluster pods. This section covers:

- **[Client Configuration](client-configuration.md)** - Automatic config detection for all environments
- **[RBAC Setup](rbac-setup.md)** - Service accounts and permissions
- **[Common Operations](common-operations/index.md)** - List, patch, and restart resources

---

#### Configuration Flow

```mermaid
graph TB
    Start[Client Request] --> ExplicitKC{Explicit<br/>kubeconfig?}
    ExplicitKC -->|Yes| UseExplicit[Use Specified Path]
    ExplicitKC -->|No| InCluster{In-Cluster<br/>Token Exists?}

    InCluster -->|Yes| UseInCluster[Use In-Cluster Config]
    InCluster -->|No| EnvKC{KUBECONFIG<br/>Env Set?}

    EnvKC -->|Yes| UseEnv[Use KUBECONFIG Path]
    EnvKC -->|No| UseHome[Use ~/.kube/config]

    UseExplicit --> CreateClient[Create Clientset]
    UseInCluster --> CreateClient
    UseEnv --> CreateClient
    UseHome --> CreateClient

    CreateClient --> Ready[Client Ready]

    %% Start node - cyan

    %% Ghostty Hardcore Theme
    style Start fill:#65d9ef,color:#1b1d1e

    %% Decision nodes - orange
    style ExplicitKC fill:#fd971e,color:#1b1d1e
    style InCluster fill:#fd971e,color:#1b1d1e
    style EnvKC fill:#fd971e,color:#1b1d1e

    %% Config resolution nodes - purple
    style UseExplicit fill:#9e6ffe,color:#1b1d1e
    style UseInCluster fill:#9e6ffe,color:#1b1d1e
    style UseEnv fill:#9e6ffe,color:#1b1d1e
    style UseHome fill:#9e6ffe,color:#1b1d1e

    %% Processing and success nodes
    style CreateClient fill:#65d9ef,color:#1b1d1e
    style Ready fill:#a7e22e,color:#1b1d1e

```

---

#### Quick Start

```go
import "k8s.io/client-go/kubernetes"

// Create a client that works everywhere
client, err := k8s.NewClient(kubeconfig, namespace)
if err != nil {
    return fmt.Errorf("failed to create client: %w", err)
}

// Use the client
deployments, err := client.ListDeployments(ctx)
```

---

#### Best Practices

| Practice | Description |
| ---------- | ------------- |
| **Use contexts everywhere** | Pass `context.Context` to all Kubernetes operations |
| **Handle cancellation** | Respect context cancellation for clean shutdowns |
| **Wrap errors with context** | Include resource type and name in error messages |
| **Default to current namespace** | Match kubectl behavior for namespace resolution |
| **Support both configs** | Always handle in-cluster and out-of-cluster scenarios |
| **Minimal RBAC** | Request only the permissions your CLI needs |

---

*Build clients that work everywhere: laptop, CI runner, or pod.*

### Packaging

Build minimal, secure container images for your Go CLI.

> **Minimal Images**
>
> Static Go binaries on distroless base images give you ~5MB images with no shell attack surface. Small image + non-root + read-only = secure container.
>

---

#### Overview

Packaging a Go CLI involves creating distributable artifacts that run anywhere. This section covers:

- **[Container Builds](container-builds.md)** - Multi-stage Dockerfiles with distroless
- **[Helm Charts](helm-charts.md)** - Deploy your CLI with Helm
- **[Release Automation](release-automation.md)** - Multi-arch builds and GoReleaser
- **[GitHub Actions](github-actions.md)** - Distribute as a reusable GitHub Action
- **[Pre-commit Hooks](pre-commit-hooks.md)** - Distribute as pre-commit hooks

---

#### Build Flow

```mermaid
graph LR
    Go[golang:1.23-alpine] --> Deps[Download Dependencies]
    Deps --> Compile[Compile Binary]
    Compile --> Binary[Static Binary]
    Distroless[distroless/static] --> Binary

    %% Ghostty Hardcore Theme
    style Go fill:#65d9ef,color:#1b1d1e
    style Deps fill:#65d9ef,color:#1b1d1e
    style Compile fill:#65d9ef,color:#1b1d1e
    style Distroless fill:#a7e22e,color:#1b1d1e
    style Binary fill:#a7e22e,color:#1b1d1e

```

---

#### Base Image Selection

| Image | Size | Use Case |
| ------- | ------ | ---------- |
| `gcr.io/distroless/static` | ~2MB | Pure Go, no CGO |
| `gcr.io/distroless/base` | ~20MB | Needs libc |
| `alpine:3.19` | ~7MB | Need shell/debugging |
| `scratch` | 0MB | Maximum minimal (no TLS certs) |

---

#### Best Practices

| Practice | Description |
| ---------- | ------------- |
| **Static binaries** | Use `CGO_ENABLED=0` for portable builds |
| **Non-root user** | Always run as non-root in containers |
| **Read-only filesystem** | Set `readOnlyRootFilesystem: true` |
| **Drop capabilities** | Remove all capabilities with `drop: ALL` |
| **Version in binary** | Inject version at build time |
| **Multi-arch support** | Build for both amd64 and arm64 |

---

*Ship binaries that run anywhere Kubernetes runs.*

### Testing Strategies

Build confidence in your CLI with comprehensive testing at every level.

> **Test at the Right Level**
>
> Unit tests catch logic bugs with fakes. Integration tests catch API contract issues. E2E tests catch workflow bugs in real clusters.
>

---

#### Overview

A well-tested CLI uses different testing strategies at different levels. This section covers:

- **[Unit Testing](unit-testing.md)** - Fake clients and interface-based design
- **[Integration Testing](integration-testing.md)** - envtest and real API servers
- **[E2E Testing](e2e-testing.md)** - Full workflow tests in CI/CD

---

#### Testing Pyramid

```mermaid
graph TB
    E2E[E2E Tests<br/>Full workflow in real cluster]
    Integration[Integration Tests<br/>Real API server with kind/envtest]
    Unit[Unit Tests<br/>Fake clients and mock interfaces]

    E2E --> Integration --> Unit

    %% Ghostty Hardcore Theme
    style E2E fill:#9e6ffe,color:#1b1d1e
    style Integration fill:#65d9ef,color:#1b1d1e
    style Unit fill:#a7e22e,color:#1b1d1e

```

---

#### Test Organization

```text
myctl/
├── cmd/
│   ├── check.go
│   └── check_test.go        # Command tests
├── pkg/
│   ├── k8s/
│   │   ├── client.go
│   │   ├── client_test.go   # Unit tests with fakes
│   │   └── fake_client.go   # Test doubles
│   └── selector/
│       ├── selector.go
│       └── selector_test.go
└── test/
    ├── e2e/                  # E2E tests
    └── fixtures/             # Test resources
```

---

#### Makefile Targets

```makefile
.PHONY: test test-unit test-integration test-e2e

test: test-unit

test-unit:
    go test -v -race ./...

test-integration:
    go test -v -tags=integration ./pkg/...

test-e2e:
    ./test/e2e/run.sh
```

---

#### Best Practices

| Practice | Description |
| ---------- | ------------- |
| **Interface first** | Design for testability with interfaces |
| **Table-driven tests** | Cover edge cases systematically |
| **Parallel tests** | Use `t.Parallel()` where safe |
| **Build tags** | Separate integration tests with `//go:build integration` |
| **Clean up** | Always clean up test resources |

---

*Test at the right level. Unit tests catch logic bugs. Integration tests catch API issues. E2E tests catch workflow bugs.*

## Kubernetes Operator

### Automating Kubernetes RBAC from Source Code Annotations

Automating Kubernetes RBAC generation from source code annotations ensures that
a controller's permissions are the ground truth. This prevents drift between
what developers request and what is actually deployed. This practice codifies
permissions alongside the controller logic that requires them, creating a
single, verifiable source for the operator's ClusterRole.

> **Manual RBAC Drift Causes Incidents**
>
> Manually maintaining RBAC policies in deployment charts separate from the
> controller's code is a common source of configuration drift. A controller's
> permission requirements, declared in source code via annotations, can easily
> diverge from the hand-edited YAML, leading to failed deployments or service
> outages when a permission is missing. A past incident involving a
> dependency-management controller was traced directly to this gap: a code
> change requiring new permissions was not manually mirrored in the deployment
> chart.
>

#### Defining Roles in Source

The source of truth for all RBAC permissions should be `+kubebuilder:rbac`
markers directly in the controller's source code. These annotations live next
to the code that needs the permissions, making them easy to review and maintain.
The `controller-gen` tool from the Kubebuilder framework parses these markers
to generate RBAC manifests.

Each marker specifies the API group, resource, and verbs required. The reconciler
for the `StateRun` custom resource, for example, requires permissions to interact
with multiple custom resources and core Kubernetes types.

A typical set of markers might look like this:

```go
//+kubebuilder:rbac:groups=testing.acme.org,resources=testruns,verbs=get;list;watch;create;update;patch;delete
//+kubebuilder:rbac:groups=testing.acme.org,resources=testruns/status,verbs=get;update;patch
//+kubebuilder:rbac:groups=testing.acme.org,resources=testdefinitions,verbs=get;list;watch
//+kubebuilder:rbac:groups="",resources=secrets,verbs=get;list;watch
```

#### The Generation Process

The process of turning annotations into a concrete RBAC manifest is handled
by a build-system target. By adding `controller-gen` to the standard
`make manifests` command, the RBAC `role.yaml` file is generated in the same
step as Custom Resource Definitions (CRDs).

The command `controller-gen rbac:roleName=manager-role` is configured to output
the generated rules into a temporary file, such as `config/rbac/role.yaml`. This
file serves as the canonical, machine-generated definition of the controller's
required permissions. It should not be edited by hand; instead, any changes must
be made to the `+kubebuilder:rbac` markers in the source code.

This generated file is an intermediate artifact, not the final deployment
manifest. It is typically excluded from Git tracking in the `.gitignore` file,
similar to other generated CRD bases.

#### Synchronizing with Deployment Manifests

To prevent drift, the generated RBAC rules must be synchronized with the
`ClusterRole` manifest used for deployment, which is often a Helm chart
template. A custom shell script handles this synchronization by replacing a
designated section within the chart's `clusterrole.yaml` template.

The script uses markers to identify the auto-managed block of rules:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: {{ .Release.Name }}-manager-role
rules:
### BEGIN GENERATED RBAC
### The content in this block is automatically generated. Do not edit manually.
- apiGroups:
  - testing.acme.org
  resources:
  - testruns
  verbs:
  - create
  - delete
  - get
  - list
  - patch
  - update
  - watch
### END GENERATED RBAC
```

The sync script reads the rules from the intermediate `config/rbac/role.yaml`
and injects them between the `BEGIN` and `END` markers. This approach allows
the `ClusterRole` to contain both generated rules and a small number of manually
managed rules that may exist outside the marked block for special-casing or
conditional logic.

#### Integrating into Pre-Commit Hooks

The entire process of generation and synchronization is automated and enforced
through a pre-commit hook. The same hook that checks for stale auto-generated Go
code (`zz_generated.deepcopy.go`) is configured to run `make manifests`.

If a developer adds or changes an RBAC annotation but forgets to run
`make manifests`, the pre-commit hook will detect that the `clusterrole.yaml`
in the Helm chart is out of sync with the generated `role.yaml`. The commit is
blocked until the developer runs the make target and stages the updated chart,
ensuring that RBAC changes are always atomically committed with the code that
requires them.

#### Handling Complex and Manual Rules

Initially, some rules may exist in the `ClusterRole` that are not backed by a
`+kubebuilder:rbac` marker. The synchronization script's marker-based approach
allows these to be preserved outside the generated block. However, the best
practice is to resolve these discrepancies by adding the corresponding
annotations to the source code, making the generated block the complete and
exclusive source of rules.

In some cases, rules may be conditional based on Helm values. For example, a
rule granting access to `secrets` and `services` was initially gated on a
`targetNamespaces` value. During an early "prove usage" phase, this conditional
logic was removed in favor of an unconditional cluster-wide grant to simplify
testing and validation. The annotation was made unconditional, and the sync
script absorbed the rule into the main generated block, demonstrating a
deliberate choice to trade least-privilege for implementation velocity, with the
intent to revisit later.

#### Verification and Testing

Automated RBAC generation impacts testing. `controller-gen` outputs resources
and verbs in alphabetical order. Any integration tests that assert on the exact
YAML content or rule order within the `ClusterRole` may need to be updated to
match the machine-generated format. Tests for RBAC should verify the *presence*
of required permissions rather than the exact textual representation of the rule
block. For example, a test that previously checked for `get;list;watch` might
fail if the generator outputs `get;list;watch`, but would pass if it correctly
checks for each verb individually.

## Managing Incompatible Dependency Updates

Strategically revert incompatible dependency updates to…

An automated dependency update lands, the build breaks, and the error points at a peer-dependency conflict two levels removed from the change you actually reviewed.
This happens the moment one dependency is bumped past a version another dependency still pins against. The fastest fix is usually to revert, not to chase the conflict upstream.

> **Peer Dependency Conflicts Can Halt Development**
>
> Incompatible peer-dependency requirements can prevent successful dependency installation, leading to stalled automated build systems and requiring immediate intervention.
>

When integrating or upgrading components, pay close attention to peer-dependency constraints. A common pitfall arises when a core dependency is updated to a version that an indirect dependency explicitly forbids. This can lead to version resolution conflicts, preventing successful builds.

#### Identifying Version Resolution Conflicts

Automated build systems often provide clear indicators of version resolution conflicts. For example, a package manager might output an error detailing the conflicting requirements:

```text
ERROR: While resolving: main-application@1.0.0
npm ERR! Found: component-a@17.0.0
npm ERR! node_modules/component-a
npm ERR!   component-a@"^17.0.0" from the root project
npm ERR!
npm ERR! Could not resolve dependency:
npm ERR! peer component-a@"^14.0.0 || ^15.0.0 || ^16.0.0" from component-b@7.4.0
npm ERR! node_modules/component-b
npm ERR!   component-b@"^7.4.0" from the root project
```

In this example, the main application requires `component-a@17.0.0`, but `component-b` (a direct or indirect dependency) peer-pins `component-a` to versions `14`, `15`, or `16`. This irreconcilable difference halts the build.

##### Strategic Reversion of Incompatible Updates

When faced with such a conflict, the most direct solution is often to revert the incompatible update. This typically involves:

1.  **Pinning the Dependency:** Explicitly set the version of the offending dependency to a known compatible version. This bypasses the breaking change introduced by the newer version.

    *   **Example:** If `Component A` was upgraded to `v17.0.0` but `Component B` requires `<=16.0.0`, revert `Component A` to `v16.0.0` (or the highest compatible version).
    *   **Action:** Update the `package.json` (or equivalent manifest file) to specify `"component-a": "16.0.0"`, or pin it directly:

        ```bash
        npm install component-a@16.0.0 --save-exact
        ```

2.  **Validating the Reversion:** After reverting, run the dependency installation process and the automated build system again to confirm that the conflict is resolved and the system builds successfully.

    *   **Verification:** Ensure there are no new version resolution errors and that all tests pass.

##### Preventing Future Conflicts

Proactive measures can significantly reduce the occurrence of such issues:

| Strategy                           | Description                                                                                                                                                                             |
| :--------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Automated Dependency Updates**   | Utilize tools that automatically suggest or apply dependency updates (e.g., Dependabot, Renovate). Configure these tools to create pull requests for updates, allowing for review and testing. |
| **Strict Peer Dependency Ranges**  | When publishing libraries, define peer dependency ranges as narrowly as possible to signal compatibility. When consuming libraries, understand the impact of broad ranges.                  |
| **Pre-merge CI Checks**            | Implement robust Continuous Integration (CI) pipelines that include dependency installation and full build validation *before* merging any dependency update.                               |
| **Regular Dependency Audits**      | Periodically review the dependency tree for potential conflicts, especially before major releases or when encountering unexpected build issues.                                           |

#### See Also

Reverting a single incompatible update is a tactical fix.
If conflicts like this keep recurring because your dependency tooling opens too many PRs, see [Consolidating Automated Dependency Updates](../consolidating-automated-dependency-updates/index.md).
That guide covers merging related updates into a single, testable change stream instead of resolving conflicts one PR at a time.

## Modular Release Pipelines

Automate version management and changelog generation…

Automated version management, changelog generation, and optimized builds for monorepos.

> **Smart Builds**
>
> Only build what changed. GitHub App tokens trigger builds correctly. Release-please handles versions automatically.
>

---

#### Overview

This guide covers implementing release automation with:

- **Release-please** for version bumping and changelog generation
- **GitHub App authentication** for proper workflow triggering
- **Change detection** to skip unnecessary builds
- **Cascade rebuilds** when shared dependencies change

```mermaid
flowchart LR
    subgraph release[Release Pipeline]
        Main[Push to Main] --> AppToken[GitHub App Token]
        AppToken --> RP[Release-Please]
        RP --> PR[Creates PR]
    end

    subgraph build[Build Pipeline]
        PR -->|pull_request event| DC[Detect Changes]
        DC --> Test[Test]
        Test --> Build[Build]
        Build --> Status[Build Status]
    end

    %% Ghostty Hardcore Theme
    style Main fill:#65d9ef,color:#1b1d1e
    style AppToken fill:#9e6ffe,color:#1b1d1e
    style RP fill:#9e6ffe,color:#1b1d1e
    style PR fill:#fd971e,color:#1b1d1e
    style DC fill:#fd971e,color:#1b1d1e
    style Test fill:#9e6ffe,color:#1b1d1e
    style Build fill:#a7e22e,color:#1b1d1e
    style Status fill:#5e7175,color:#f8f8f3

```

---

#### The Problem

Traditional CI/CD pipelines rebuild everything on every commit. In a monorepo with multiple components, this means:

- Unnecessary compute time for unchanged components
- Longer feedback loops for developers
- Wasted resources on duplicate work

Additionally, release-please using the default `GITHUB_TOKEN` won't trigger build pipelines on its PRs -- a [GitHub security measure](https://docs.github.com/en/actions/security-guides/automatic-token-authentication#using-the-github_token-in-a-workflow) to prevent infinite loops.

---

#### The Solution

A modular pipeline architecture that:

1. Uses a **GitHub App token** for release-please (triggers `pull_request` events correctly)
2. Detects which components changed
3. Only builds affected components
4. Automatically versions and releases based on commits

---

#### Guides

| Guide | Description |
| ----- | ----------- |
| [Release-Please Configuration](release-please/index.md) | Setting up automated versioning with GitHub App |
| [Change Detection](change-detection.md) | Detecting and cascading changes |
| [Workflow Triggers](workflow-triggers.md) | GitHub App token vs GITHUB_TOKEN |
| [Protected Branches](protected-branches.md) | Working with branch protection rules |

---

#### Prerequisites

Before implementing release pipelines, set up a GitHub App for your organization:

- [GitHub App Setup](../../secure/github-apps/index.md) - Create and configure the App
- [Token Generation](../../patterns/github-actions/actions-integration/token-generation/index.md) - Generate tokens in workflows

---

#### Architecture

##### Build Pipeline

Runs on pull requests (including release-please PRs with GitHub App token):

```mermaid
flowchart TD
    subgraph detect[Change Detection]
        Contracts[Contracts Changed?]
        Backend[Backend Changed?]
        Frontend[Frontend Changed?]
        Charts[Charts Changed?]
    end

    subgraph cascade[Cascade Logic]
        BNB[Backend Needs Build]
        FNB[Frontend Needs Build]
    end

    subgraph build[Conditional Build]
        Test[Test Node Packages]
        BB[Build Backend]
        BF[Build Frontend]
        HC[Helm Charts]
    end

    Contracts -->|yes| BNB
    Contracts -->|yes| FNB
    Backend -->|yes| BNB
    Frontend -->|yes| FNB

    BNB --> Test
    FNB --> Test
    BNB --> BB
    FNB --> BF
    Charts --> HC

    %% Ghostty Hardcore Theme
    style Contracts fill:#fd971e,color:#1b1d1e
    style Backend fill:#fd971e,color:#1b1d1e
    style Frontend fill:#fd971e,color:#1b1d1e
    style Charts fill:#fd971e,color:#1b1d1e
    style BNB fill:#a7e22e,color:#1b1d1e
    style FNB fill:#a7e22e,color:#1b1d1e
    style Test fill:#9e6ffe,color:#1b1d1e
    style BB fill:#a7e22e,color:#1b1d1e
    style BF fill:#a7e22e,color:#1b1d1e
    style HC fill:#bded5f,color:#1b1d1e

```

##### Release Pipeline

Runs on main branch pushes:

```mermaid
flowchart LR
    Main[Push to Main] --> Token[Generate App Token]
    Token --> RP[Release Please]
    RP --> DC[Detect Changes]
    DC --> Test[Test]
    DC --> Build[Build]
    Build --> Scan[Security Scan]
    Scan --> Deploy[Deploy Signal]

    %% Ghostty Hardcore Theme
    style Main fill:#65d9ef,color:#1b1d1e
    style Token fill:#9e6ffe,color:#1b1d1e
    style RP fill:#9e6ffe,color:#1b1d1e
    style DC fill:#fd971e,color:#1b1d1e
    style Test fill:#9e6ffe,color:#1b1d1e
    style Build fill:#a7e22e,color:#1b1d1e
    style Scan fill:#f92572,color:#1b1d1e
    style Deploy fill:#e6db74,color:#1b1d1e

```

---

#### Quick Start

1. [Set up GitHub App](../../secure/github-apps/index.md) for your organization
2. [Configure release-please](release-please/index.md) with App token
3. [Set up change detection](change-detection.md) for your components
4. [Handle protected branches](protected-branches.md) if applicable

---

#### Related

- [GitHub App Setup](../../secure/github-apps/index.md) - Machine identity for automation
- [Idempotency Patterns](../../patterns/efficiency/idempotency/index.md) - Making reruns safe
- [Three-Stage Design](../../patterns/architecture/three-stage-design.md) - Complex workflows

### Release-Please Configuration

[Release-please](https://github.com/marketplace/actions/release-please-action) automates version management based on conventional commits. It creates release PRs with updated changelogs, version bumps, and Git tags.

> **Schema Validation**
>
> Always include the `$schema` property in your config file. It catches invalid options immediately and saves debugging time.
>

---

#### Overview

Release-please reads your commit history and:

1. Groups changes by type (feat, fix, chore, etc.)
2. Generates changelogs
3. Bumps versions according to semantic versioning
4. Creates pull requests for releases
5. Tags releases when PRs merge

---

#### Configuration Files

##### release-please-config.json

The main configuration file defines packages and their versioning behavior:

```json
{
  "$schema": "https://raw.githubusercontent.com/googleapis/release-please/main/schemas/config.json",
  "include-v-in-tag": false,
  "tag-separator": "-",
  "changelog-sections": [
    { "type": "feat", "section": "Features" },
    { "type": "fix", "section": "Bug Fixes" },
    { "type": "perf", "section": "Performance" },
    { "type": "refactor", "section": "Code Refactoring" },
    { "type": "docs", "section": "Documentation", "hidden": true },
    { "type": "chore", "section": "Maintenance" },
    { "type": "test", "section": "Tests", "hidden": true },
    { "type": "ci", "section": "CI/CD", "hidden": true }
  ],
  "packages": {
    "charts/my-app": {
      "release-type": "helm",
      "component": "my-app",
      "include-component-in-tag": false
    },
    "packages/backend": {
      "release-type": "node",
      "component": "backend",
      "package-name": "my-backend",
      "include-component-in-tag": true
    },
    "packages/frontend": {
      "release-type": "node",
      "component": "frontend",
      "package-name": "my-frontend",
      "include-component-in-tag": true
    }
  },
  "separate-pull-requests": true
}
```

##### .release-please-manifest.json

Tracks current versions for each package:

```json
{
  "charts/my-app": "1.0.0",
  "packages/backend": "1.0.0",
  "packages/frontend": "1.0.0"
}
```

---

#### Configuration Options

##### Global Options

| Option | Description | Example |
| -------- | ------------- | --------- |
| `include-v-in-tag` | Prefix tags with `v` | `true` = `v1.0.0`, `false` = `1.0.0` |
| `tag-separator` | Separator between component and version | `-` = `backend-1.0.0` |
| `separate-pull-requests` | Create one PR per component | Recommended for monorepos |
| `changelog-sections` | How to group commits in changelogs | See example above |

##### Package Options

| Option | Description | Values |
| -------- | ------------- | -------- |
| `release-type` | Package ecosystem | `node`, `helm`, `simple`, `python`, `go`, etc. |
| `component` | Component name for tagging | Any string |
| `include-component-in-tag` | Include component in tag | `true` = `backend-1.0.0` |
| `package-name` | Package name (for node, etc.) | Matches package.json name |

---

#### Schema Validation

Always validate configuration against the official schema:

```json
{
  "$schema": "https://raw.githubusercontent.com/googleapis/release-please/main/schemas/config.json"
}
```

This catches invalid options immediately. Options like `release-name` don't exist. The schema prevents wasted debugging time.

---

#### In This Section

- [Release Types](release-types.md) - Node, Helm, Simple, and changelog customization
- [Extra-Files](extra-files.md) - Version tracking in arbitrary files
- [Workflow Integration](workflow-integration.md) - GitHub Actions setup and outputs
- [Troubleshooting](troubleshooting.md) - Common issues and solutions

---

#### Related

- [Change Detection](../change-detection.md) - Skip unnecessary builds
- [Workflow Triggers](../workflow-triggers.md) - GITHUB_TOKEN compatibility
- [Content Comparison](../../../patterns/github-actions/use-cases/work-avoidance/content-comparison.md) - Skip version-only changes

---

#### References

- [Release-please Action](https://github.com/marketplace/actions/release-please-action) - GitHub Marketplace
- [Release-please Repository](https://github.com/googleapis/release-please) - googleapis
- [Manifest Releaser Documentation](https://github.com/googleapis/release-please/blob/main/docs/manifest-releaser.md) - Monorepo configuration
- [Configuration Schema](https://raw.githubusercontent.com/googleapis/release-please/main/schemas/config.json) - JSON schema for validation

## Open Source Project Templates

Production-ready templates for CONTRIBUTING.

Copy-paste templates for open source project documentation based on real OpenSSF Best Practices Badge certification work. CONTRIBUTING.md, SECURITY.md, and GitHub issue forms with realistic SLAs and proven compliance.

> **Source Material**
>
> These templates come from the [readability project's OpenSSF certification](https://github.com/adaptive-enforcement-lab/readability) (PRs [#93](https://github.com/adaptive-enforcement-lab/readability/pull/93), [#94](https://github.com/adaptive-enforcement-lab/readability/pull/94), [#95](https://github.com/adaptive-enforcement-lab/readability/pull/95)).
>

---

#### Why These Templates Matter

OpenSSF Best Practices Badge certification revealed the pattern: most projects have solid technical infrastructure but lack **documentation**.

The badge criteria require:

- ✅ CONTRIBUTING.md with development setup and testing requirements
- ✅ SECURITY.md with disclosure process and response timelines
- ✅ Issue templates for bug reports and feature requests
- ✅ Clear communication of contribution guidelines

These are the main gap for well-maintained projects. Templates fill the gap.

---

#### Template Library

##### CONTRIBUTING.md Template

The [CONTRIBUTING.md template](contributing-template.md) provides:

- Annotated template with placeholders for project-specific details
- Real example from production (readability project)
- Development setup, code style, testing requirements
- Pull request process and commit message conventions
- Code review requirements

[View CONTRIBUTING Template →](contributing-template.md)

---

##### SECURITY.md Template

The [SECURITY.md template](security-template.md) provides:

- Template with realistic SLAs and private disclosure mechanisms
- Real example from production (readability project)
- Supported versions table
- Reporting process (GitHub Security Advisories + email)
- Response timelines by severity level
- Security measures documentation

[View SECURITY Template →](security-template.md)

---

##### GitHub Issue Templates

The [GitHub issue templates](issue-templates.md) provide:

- Bug report YAML form template
- Feature request YAML form template
- Template configuration (config.yml)
- Structured fields with validation

[View Issue Templates →](issue-templates.md)

---

#### OpenSSF Best Practices Alignment

How these templates satisfy OpenSSF Badge criteria:

| Criterion | Template | Compliance |
|-----------|----------|------------|
| **Documentation** | CONTRIBUTING.md | ✅ Explains how to contribute |
| **Bug Reporting** | Bug Report template | ✅ Structured process |
| **Enhancement Proposals** | Feature Request template | ✅ Clear submission path |
| **Security Process** | SECURITY.md | ✅ Disclosure mechanism |
| **Response Timelines** | SECURITY.md SLAs | ✅ Realistic commitments |
| **Testing Requirements** | CONTRIBUTING.md | ✅ Coverage thresholds |
| **Code Review** | CONTRIBUTING.md PR process | ✅ Approval requirements |

##### Badge Checklist Mapping

✅ **Contributing file**: CONTRIBUTING.md with setup, testing, PR process

✅ **Bug reporting**: Issue templates with structured fields

✅ **Enhancement proposals**: Feature request template

✅ **Security disclosure**: SECURITY.md with private channel (Security Advisories)

✅ **Security response**: Documented SLAs (48hr initial, 7 day update, 90 day resolution)

---

#### Common Gaps These Templates Fill

##### 1. Missing Security Disclosure Process

**Problem**: No SECURITY.md, reporters open public issues with vulnerability details.

**Fix**: SECURITY.md with GitHub Security Advisories link + email fallback.

##### 2. Unrealistic SLAs

**Problem**: SECURITY.md promises "immediate response" that never happens.

**Fix**: Realistic timelines (48 hours, not "immediately"). Better to under-promise and over-deliver.

##### 3. Unstructured Bug Reports

**Problem**: Issues say "it doesn't work" with zero details.

**Fix**: YAML issue templates with required fields for reproduction steps, environment, logs.

##### 4. No Testing Requirements

**Problem**: PRs without tests get merged, coverage drops.

**Fix**: CONTRIBUTING.md explicitly states coverage threshold and test commands.

##### 5. No Development Setup

**Problem**: Contributors can't set up project locally.

**Fix**: CONTRIBUTING.md with prerequisite list and installation commands.

---

#### Customization Checklist

When adapting these templates:

- [ ] Replace `[PROJECT_NAME]` with actual project name
- [ ] Replace `[ORG]` with GitHub organization
- [ ] Replace `[LANGUAGE]`, `[VERSION]` with tech stack
- [ ] Update install commands (`npm install`, `pip install`, `go mod download`)
- [ ] Update test commands (`npm test`, `pytest`, `go test`)
- [ ] Update linter/formatter names (`eslint`, `black`, `golangci-lint`)
- [ ] Set realistic SLA timelines based on team capacity
- [ ] Update supported versions table in SECURITY.md
- [ ] Configure issue template labels to match your project
- [ ] Update security measures list (SBOM, scanning tools, etc.)

---

#### Related Patterns

- Blog: [OpenSSF Best Practices Badge in 2 Hours](../../blog/posts/2025-12-17-openssf-badge-two-hours.md) - How these templates enable fast certification
- [SLSA Provenance Implementation](../../enforce/slsa-provenance/slsa-provenance.md) - Security measures referenced in SECURITY.md
- [SBOM Generation](../../secure/sbom/sbom-generation.md) - Supply chain transparency

---

*The gap is never the code. It's the documentation. These templates close that gap. Copy, paste, customize, commit. OpenSSF Badge unlocked.*

## Standardizing CI/CD with Shared Templates and Reusable Components

Standardize CI/CD pipelines with shared templates…

Centralizing and standardizing CI/CD pipeline definitions through the adoption of shared
templates and consolidation of related tooling into reusable components ensures consistency
across diverse projects and significantly reduces maintenance overhead. This approach
promotes a unified operational model for software delivery.

#### Adopting a Standardized CI/CD Template

The foundation of a consistent CI/CD strategy lies in the widespread adoption of a
standardized pipeline definition template. This template acts as the canonical source for
how pipelines are structured and executed across an organization. Instead of each project
maintaining its unique configuration, all projects pull from a versioned, centrally managed
template. For instance, a common practice involves updating project-specific pipeline
definition files to directly reflect the latest version of a distributed template, replacing
older, divergent configurations. This ensures that every pipeline benefits from the latest
best practices and tooling updates without manual intervention or configuration drift.

##### Consolidating Tooling into Reusable Components

Beyond templates, standardizing CI/CD requires consolidating common operational logic into
reusable, versioned components, typically distributed as container images or shared
libraries. This includes functionalities like environment detection and ingress path validation. For example, rather than embedding custom bash scripts within each
pipeline for detecting the deployment environment (e.g., development, staging, production),
this logic can be baked directly into a standardized build image. This central utility
then exposes simple commands or environment variables that pipelines can consume,
abstracting away the underlying implementation details and ensuring consistent behavior
across all services.

##### Eliminating Inline Scripting and Duplication

A key benefit of this standardization is the drastic reduction in inline scripting and
duplicated logic within individual pipeline definitions. When common tasks are handled by
shared components, the pipeline definition itself becomes leaner and more declarative.
Observe the impact when custom, project-specific scripts are replaced by integrated commands
from a shared CI/CD toolkit. What might have previously been dozens of lines of inline bash
for environment setup or utility calls can be reduced to a single, high-level command
invocation, vastly improving readability and maintainability. This also eradicates the
common anti-pattern of copy-pasting complex scripts across multiple projects, which
invariably leads to inconsistencies and difficult-to-patch vulnerabilities.

##### Streamlining Validation Processes

Specialized validation steps, which are critical for quality and security, are prime
candidates for consolidation. Historically, these might involve separate container images
or complex configurations for each validation type. A standardized approach integrates these
checks directly into the shared CI/CD toolkit. For example, a dedicated container previously
used for "resource access path validation" can be retired. Its functionality is instead
absorbed into the primary platform utility, executed via a subcommand like
`platform-utility validate resource-paths`. This simplifies the pipeline definition by
removing external dependencies and ensures that validation logic is consistently applied
and updated in one place.

| Feature             | Before Standardization                                   | After Standardization                                      |
| :------------------ | :------------------------------------------------------- | :--------------------------------------------------------- |
| **Pipeline Definition** | Project-specific, often with inline scripts and custom logic | Leverages central template, declarative, minimal custom logic |
| **Environment Detection** | Inline bash scripts per project                      | Integrated into shared build image, accessed via simple command |
| **Validation Tools** | Separate containers or scripts for each validation type  | Consolidated into core platform utility, run as subcommands |
| **Maintenance**     | High effort, updates required per project                | Low effort, updates propagate from central template/components |
| **Consistency**     | Varies widely across projects                            | High, enforced by shared definitions and tools             |

##### Version Control and Template Management

Effective management of shared templates and components relies heavily on robust version
control. Templates should be versioned, allowing projects to explicitly declare which
version they depend on. This provides a clear upgrade path and enables rollbacks if issues
arise. When a project updates its pipeline to a newer template version, the expectation is
that its local CI/CD configuration file becomes byte-identical to the source template.
Automated checks can verify this adherence, flagging any deviations. This disciplined
approach ensures that all projects benefit from improvements while maintaining control
over changes.

> **Beware of Template Divergence**
>
> Allowing project-specific customizations to drift from the core template undermines
> standardization. Regularly audit pipelines for deviations and enforce policies
> that guide permissible extensions, ensuring critical updates are not missed.
>

##### Benefits of Centralization and Standardization

The benefits of centralizing and standardizing CI/CD pipelines are profound. It drastically
reduces boilerplate code, leading to simpler, more readable pipeline definitions.
Consistency is guaranteed, as all projects operate under the same set of rules and use
the same tooling, which simplifies troubleshooting and debugging. Maintenance overhead is
significantly lowered because updates, bug fixes, or security patches to common functionality
only need to be applied in one central location. This unified approach fosters a more secure,
efficient, and scalable software delivery ecosystem.

## Structured Component Version Promotion

Promotion gates, immutable artifacts, and approval…

One artifact, one version, every environment. That is the whole rule. Skip it and you get environment drift, hotfixes that only work in staging, and production incidents nobody can reproduce because "it" was never really the same build twice.

!!! warning
    Promoting component versions without clear gates and an immutable artifact leads to environment drift, unexpected behavior, and production issues that are hard to trace back to a specific change.

#### Defining Deployment Environments

A promotion strategy needs clearly scoped environments, each with a distinct job in the release lifecycle.

| Environment     | Purpose                                                             | Key Characteristics                                                   |
| :-------------- | :------------------------------------------------------------------- | :------------------------------------------------------------------- |
| **Development**   | Individual developer workstations; early-stage feature work.         | Flexible, often incomplete or unstable.                               |
| **Integration**   | Continuous integration and automated testing.                        | Mirrors production closely enough for automated validation to mean something. |
| **Staging**       | Pre-production testing, user acceptance, performance validation.     | Production-like data and scale; the last gate before real traffic.   |
| **Production**    | Live environment serving end users.                                  | Stable, secured, continuously monitored.                              |

##### Version Pinning and Immutability

Every component version promoted through the environments must be immutable. Once a specific version (for example `0.1.22`) is built and tested, that exact artifact, identified by its unique tag or digest, is what deploys to every environment after that.
Configuration changes per environment; the artifact does not.

Do not trust the tag alone. Verify the digest before you promote:

```bash
### Confirm the artifact tested in staging is the exact one about to ship to production
STAGING_DIGEST=$(skopeo inspect docker://registry.example.com/component-x:0.1.22 --format '{{.Digest}}')
PROD_DIGEST=$(yq '.image.digest' environments/production/values.yaml)

if [ "$STAGING_DIGEST" != "$PROD_DIGEST" ]; then
  echo "Digest mismatch: production is about to ship a different build than the one tested in staging" >&2
  exit 1
fi
```

A tag can be overwritten. A digest cannot. Gate the promotion on the digest check, not the tag.

##### Establishing Promotion Gates

Promotion gates are the checkpoints a component version must clear before it advances. Each one should be enforced by tooling, not by a checklist someone reads and forgets.

- **Automated Testing**: Unit, integration, and end-to-end tests pass with defined coverage and success thresholds.
- **Security Scans**: SAST/DAST and dependency vulnerability scans clear at the defined severity threshold.
- **Configuration Review**: Environment-specific overrides (for example in a `values.yaml` for containerized deployments) are correct and accounted for.
- **Manual Approval**: Staging and Production need a human sign-off, not just green CI.
  Enforce it with a GitHub Actions [environment protection rule](https://docs.github.com/en/actions/deployment/targeting-different-environments/using-environments-for-deployment)
  or an Argo CD manual sync, so the approval is a platform control, not a step in a wiki page.

##### The Promotion Process

Automate the promotion process in CI/CD so every version follows the same path.

1. **Build & Version**: Component is built, versioned (for example `0.1.22`), and the artifact is stored with a content digest.
2. **Integrate & Test**: Deployed to the Integration environment; automated tests run against it.
3. **Qualify & Certify**: Deployed to Staging; UAT, performance, and security testing run against the same artifact.
4. **Release & Monitor**: Once Staging gates pass, the same immutable artifact deploys to Production. This is typically a manifest or values-file update referencing the promoted version, landed via a commit like `chore(promote): component-x 0.1.22 -> production`.
5. **Rollback Capability**: A tested path back to the previous stable version exists before you need it, not after.

Wired into GitHub Actions, the promotion itself looks like this:

```yaml
### .github/workflows/promote.yml
name: Promote to Production

on:
  workflow_dispatch:
    inputs:
      version:
        description: "Component version to promote (e.g. 0.1.22)"
        required: true

jobs:
  promote:
    runs-on: ubuntu-latest
    environment: production # requires reviewer approval, configured in repo settings
    steps:
      - uses: actions/checkout@v4

      - name: Confirm the version cleared the staging gate
        env:
          VERSION: ${{ inputs.version }}
        run: |
          gh api "repos/${{ github.repository }}/deployments?environment=staging&ref=v${VERSION}" \
            --jq '.[0].id' | xargs -I{} gh api "repos/${{ github.repository }}/deployments/{}/statuses" \
            --jq '.[0].state' | grep -q success

      - name: Bump the production image tag
        env:
          VERSION: ${{ inputs.version }}
        run: |
          yq -i '.image.tag = strenv(VERSION)' environments/production/values.yaml

      - name: Open the promotion PR
        env:
          VERSION: ${{ inputs.version }}
        run: |
          git checkout -b "promote/${VERSION}"
          git commit -am "chore(promote): component-x ${VERSION} -> production"
          gh pr create \
            --title "Promote component-x ${VERSION} to production" \
            --body "Staging gates passed. Promoting the same immutable artifact, no rebuild."
```

The `environment: production` line is what actually enforces the manual approval. Without it, this workflow is a suggestion; with it, GitHub blocks the job until an approver signs off.

#### See Also

This article covers the promotion decision process: the gates, the immutability check, and the workflow that enforces sign-off.
For the deployment mechanics that sit underneath it, including Kustomize overlays, Argo CD sync policies, load testing, and rollback
scripting, see [Environment Progression Testing](../../patterns/architecture/environment-progression.md).

## Type-Safe CI Logic and the Dangers of Implicit Coercion

A practice guide to preventing silent…

Continuous integration pipelines that silently do the wrong thing are among the
most hazardous sources of failure in automated release systems. When a job
intended to act as a safety gate passes with a "green" status but fails to perform
its actual function, it erodes trust and can lead to accidental deployments.
This often stems from a mismatch between the data types declared in
configuration and the comparison logic used in the scripts that consume that
data.

> **A Skipped or Mis-flagged Job Is a Green Job**
>
> The most dangerous CI failures don't raise errors. They simply pass, having
> done the wrong thing or nothing at all. A deployment script that intends to run
> on a release but is fed a mis-interpreted flag may simply publish a development
> build instead, reporting success. Nothing fails, but the release never happens.
>

#### Anatomy of a Silent Failure

A common failure pattern involves boolean flags passed as inputs to reusable
workflows. In one incident, a central build-and-publish workflow was designed
to be triggered by an upstream release-creation process. The calling workflow
would pass an input, `is_release_candidate`, to signal whether the current
build should be published as a formal release or a pre-release artifact.

The release-automation tool correctly calculated the value and passed it to the
build workflow. However, the build workflow's logic contained a subtle but
critical flaw:

```yaml
if: inputs.is_release_candidate == true
##  # ... logic to publish a formal release
```

The problem was that the `is_release_candidate` input was declared with
`type: string`. The calling workflow was passing the *string* `"true"` or
`"false"`. The condition `inputs.is_release_candidate == true` compared the
string `"true"` against the boolean `true`, which will always evaluate to
false in this context. As a result, the formal release logic was *never*
executed. The workflow would proceed, fall through to the next step, and publish
a development build instead. The job completed successfully, but the intended
release was never published, and no alert was raised.

#### Configuration Inputs Are Often Strings

Many CI/CD systems serialize all workflow inputs into strings, regardless of
their original type. A boolean `true` in a calling workflow often becomes the
string `"true"` in the downstream job. This puts the responsibility on the
consuming script to handle the value correctly. The logic must anticipate a
string and compare it to a string.

The fix for the silent failure was simple: treat the input as the string it is.

```yaml
### Correct comparison for a string input
if: inputs.is_release_candidate == 'true'
##  # ... logic to publish a formal release
```

This ensures the comparison is between two values of the same type. A small
table summarizes the correct approach for different contexts within a typical
CI workflow file:

| Context | Declaration | Correct Comparison |
| :--- | :--- | :--- |
| Workflow Expression | `type: boolean` | `inputs.my_flag == true` |
| Workflow Expression | `type: string` | `inputs.my_flag == 'true'` |
| `run:` (Shell Script) | `type: string` | `[ "$MY_FLAG" == "true" ]` |

In the shell row, the step maps the input to `MY_FLAG` under `env:`.

This explicit-comparison principle is the first line of defense against type
coercion bugs.

#### The Perils of "Truthy" Evaluation in Scripts

When these string-based values are passed from the CI runner's environment into
shell scripts or other interpreted languages, the problem gets worse. Many
languages have a concept of "truthiness," where non-empty values are
automatically coerced to `true` in a boolean context.

Consider a shell script inside a `run:` block. The step sets
`IS_RELEASE_CANDIDATE: ${{ inputs.is_release_candidate }}` under `env:`. A string
input written straight into the script would be run as code:

```bash
### WARNING: This is a common bug
if [ "$IS_RELEASE_CANDIDATE" ]; then
  echo "Release candidate detected, running release steps..."
##  # This will run for BOTH "true" and "false"
fi
```

In Bash, the `[ string ]` test checks if the string is non-empty. Since both
`"true"` and `"false"` are non-empty strings, this condition will pass in
both cases. A flag explicitly set to `false` to prevent a release would
instead be interpreted as a signal to proceed.

The same issue exists in other common CI scripting languages:

- **Python**: `bool("false")` evaluates to `True`.
- **JavaScript**: `Boolean("false")` evaluates to `True`.

This behavior, where `"false"` means `true`, is a recipe for unintended
consequences. Automation logic must never rely on implicit truthiness for
flags.

#### Enforcing Strictness in Comparisons

To build robust CI logic, always perform explicit, type-aware comparisons.

- **Check for the literal string**: Instead of checking for existence, check
  for the exact value.

  ```bash
##  # Correct way to check in shell
  if [ "$IS_RELEASE_CANDIDATE" == "true" ]; then
    echo "Release candidate detected, running release steps..."
  fi
  ```

- **Use type-strict operators**: When available, use operators that prevent
  type coercion, such as JavaScript's `===`.

- **Normalize values early**: A good practice is to read the string input once
  at the beginning of a script, convert it to a true boolean, and use that
  variable throughout. This contains the "unsafe" string handling to a single,
  explicit block.

  ```bash
  IS_RELEASE=false
  if [ "$IS_RELEASE_CANDIDATE" == "true" ]; then
    IS_RELEASE=true
  fi

##  # ... later in the script
  if [ "$IS_RELEASE" == true ]; then
##    # ... safe, explicit logic
  fi
  ```

#### Defensive Parameter and Schema Definition

While scripts must be defensive, the workflow definition itself can help. When
a CI system allows it, define the `type` of each input. Setting `type: boolean`
for a flag makes the runner responsible for passing a proper boolean,
simplifying the consuming logic.

However, if you cannot control the type (e.g., in systems that default all
inputs to strings), the responsibility falls to the documentation and the
implementation. The description of the input should explicitly state that it is
a string representation of a boolean (e.g., `"true"` or `"false"`) and must
be handled as such.

#### Auditing for Weak Logic

The silent failure involving `is_release_candidate` was discovered during a
broad, cross-repository audit of CI workflow patterns. This highlights the need
for proactive review. It is not enough to fix these issues as they are
discovered; teams should periodically audit their automation logic for these
specific anti-patterns:

- Vague `if [ "$VAR" ]` checks in shell scripts.
- Use of type-coercing equality operators (`==` in JavaScript, for example) on
  configuration inputs.
- Workflow `if:` conditions that compare a variable to a bare `true` or `false`
  without confirming the variable's type.
- Missing `default:` values for workflow inputs, which can lead to null/empty
  strings that have their own truthiness behaviors.

By treating CI/CD logic with the same rigor as application code. This means
enforcing strict types and explicit comparisons. Doing so allows us to build
more reliable, predictable, and safe automation pipelines.

## Versioned Documentation

Deploy version-tagged documentation alongside releases using…

Deploy documentation versions that align with software releases using MkDocs Material and mike.

> **Version Alignment**
>
> Users need docs that match the version they're running. Integrate release-please with mike to deploy version-tagged documentation alongside software releases.
>

---

#### Overview

Versioned documentation solves a critical problem: users need docs that match the version they're running, not the latest development state.

This pattern integrates with [release-please](../release-pipelines/release-please/index.md) to deploy version-tagged documentation alongside software releases.

---

#### Architecture

```mermaid
graph TB
    subgraph Triggers["Triggers"]
        A[Push to main]
        B[Manual dispatch]
    end

    subgraph Pipeline["Unified Pipeline"]
        C[Release Please]
        D[Detect Changes]
        E{Release<br/>Created?}
        F[Build Artifacts]
        G[Deploy Versioned Docs]
        H[Deploy Dev Docs]
    end

    subgraph Outputs["Documentation Versions"]
        I["v1.2.3 (release)"]
        J["v1 (alias)"]
        K["latest (default)"]
        L["dev (continuous)"]
    end

    A --> C
    B --> C
    C --> D
    D --> E
    E -->|Yes| F
    E -->|Yes| G
    E -->|No| H
    F --> I
    G --> I
    G --> J
    G --> K
    H --> L

    %% Ghostty Hardcore Theme
    style A fill:#f92472,color:#1b1d1e
    style B fill:#f92472,color:#1b1d1e
    style C fill:#65d9ef,color:#1b1d1e
    style D fill:#65d9ef,color:#1b1d1e
    style E fill:#e6db74,color:#1b1d1e
    style F fill:#a7e22e,color:#1b1d1e
    style G fill:#a7e22e,color:#1b1d1e
    style H fill:#a7e22e,color:#1b1d1e
    style I fill:#ae81ff,color:#1b1d1e
    style J fill:#ae81ff,color:#1b1d1e
    style K fill:#ae81ff,color:#1b1d1e
    style L fill:#ae81ff,color:#1b1d1e
```

---

#### Key Concepts

##### Version Aliasing

Mike manages documentation versions with aliases:

| Version | Alias | Purpose |
| --------- | ------- | --------- |
| `1.2.3` | `v1`, `latest` | Current stable release |
| `1.1.0` | | Previous releases |
| `dev` | | Continuous from main branch |

Users selecting "v1" always get the latest 1.x release. The `latest` alias points to the most recent stable version.

##### Deployment Strategy

| Trigger | Action |
| --------- | -------- |
| Release created | Deploy versioned docs with aliases |
| Docs changed (no release) | Deploy to `dev` only |
| No docs changes | Skip documentation build entirely |

---

#### In This Section

- [Mike Configuration](mike-configuration.md) - MkDocs + mike setup
- [Pipeline Integration](pipeline-integration.md) - Unified release workflow
- [Version Strategies](version-strategies.md) - Aliasing and navigation patterns

---

#### Related

- [Release-Please Configuration](../release-pipelines/release-please/index.md) - Version management
- [Change Detection](../release-pipelines/change-detection.md) - Skip unnecessary builds
- [Work Avoidance](../../patterns/efficiency/work-avoidance/index.md) - Conditional job execution

#### Live Example

See this pattern in action at [readability.adaptive-enforcement-lab.com](https://readability.adaptive-enforcement-lab.com): a docs site with version selector powered by mike and release-please.
