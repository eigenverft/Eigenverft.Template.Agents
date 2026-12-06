---
name: review-software-boundaries
description: Use for a read-only review when the user requests an assessment of software boundaries or concrete alternative arrangements for capabilities and responsibilities. Compare the current arrangement with multiple credible alternatives at the relevant structural level, including source organization, modules, components, build units, libraries, packages, services, deployment units, and repositories. Assess cohesion, independence, contracts, trade-offs, and costs, and recommend the most suitable arrangement without implementing it.
---

# Choosing software boundaries

A software boundary determines which responsibilities, contracts, implementation details, or artifacts belong together and which can remain independent. Good boundaries preserve coherent behavior while allowing useful independence. Excessive breadth and unnecessary fragmentation both impose recurring costs on consumers and maintainers.

Use this guide when adding functionality, proposing an extraction, or reconsidering an existing arrangement. Apply it at the relevant level, whether the goal concerns source organization, modules, components, build units, libraries, packages, services, deployment units, or repositories. Aim for coherent responsibilities and supportable contracts, not a particular unit count or topology. Consumer means any caller or user of a unit, including another part of the same codebase. Distribution, version resolution, and release considerations apply where the boundary actually controls them.

## Review scope and working mode

Resolve the review target and scope from the user's request. If no narrower scope is specified, examine the entire available project or established review subject. Ground the review in actual responsibilities, source, interfaces, dependencies, and relevant available evidence; external consumers are not required. Respect explicit scope exclusions and disclose material evidence limitations.

This is a read-only review. Inspect authorized sources without modifying files, repository or Git state, dependencies, or application behavior. Do not execute builds, tests, generators, or project scripts. Return the comparison and recommendation in chat, following the decision method below. Implementation requires a separate request.

## What each boundary controls

| Boundary | What it separates | What it does not establish |
| --- | --- | --- |
| Repository | Source history, access, collaboration, and automation | Independent versions or runtime isolation |
| File / directory | Source placement and navigation | Encapsulation, independent builds, or deployment |
| Namespace | Names and API organization | Encapsulation, deployment, or dependency isolation by naming alone |
| Module / component | A responsibility and its exposed contracts; visibility and dependency constraints where enforced | A requirement for a separate build, release, or process |
| Project / build target | Build configuration, references, and build inputs and outputs | A requirement to publish a package |
| Compiled artifact / assembly | Compiled code, symbols or types, identity, and linkage or visibility rules | Independent installation, version selection, or runtime isolation |
| Package / distribution unit | A distribution identity and version, artifacts, and declared dependencies | A process boundary or private runtime copy of each dependency |
| Runtime process | An execution and memory boundary | Independent source ownership or release management |
| Deployment unit | What is installed, deployed, and managed together | Independent source, package, or process boundaries |

The exact effect of each boundary depends on the language, tools, and runtime. A package can contain multiple compiled artifacts, platform-specific assets, or only dependencies. Several packages can live in one repository and release independently; separate repositories can still produce tightly coupled packages.

Internal modules need not become public packages or separately deployed components. Extracting an implementation detail may turn an easily changed internal agreement into a supported contract across a new boundary. Conversely, separate namespaces or directories do not by themselves let consumers build, use, or upgrade functionality independently.

Code reuse asks whether implementations should be shared. Independent versioning asks whether consumers benefit from choosing and updating them separately. Neither answer determines the other.

## How shared dependencies behave

A direct dependency is required directly by a consuming unit; a transitive dependency is reached through another dependency. All reachable dependencies form its dependency closure. Consider the dependency mechanism relevant to the boundary, including imports, build references, linking, package resolution, or runtime connections.

Some dependency mechanisms select one shared version or implementation for a given identity within a resolution scope. Others permit multiple versions or isolate dependencies through separate environments, artifacts, or runtime contexts. Selection rules, scopes, version constraints, and overrides depend on the ecosystem and configuration. Establish what is actually resolved, built, loaded, and shared rather than assuming that each caller has a private copy or that the highest requested version wins.

### A diamond means two paths to the same dependency

A **dependency diamond** occurs when two branches from one consumer meet at a shared dependency. Here, the application chooses two components directly, and both require `Route.Primitives` transitively. The bottom node represents one shared dependency identity reached twice. Whether that identity resolves to one implementation or version depends on the actual dependency mechanism.

In dependency diagrams, arrows point from a consumer toward the unit it depends on. Labels state dependency requirements. Other visuals below explicitly identify containment or diagnostic flow instead.

```mermaid
flowchart TD
    app["Application"] -->|depends on| hosting["Harbor.Hosting"]
    app -->|depends on| filtering["Gate.Filtering"]
    hosting -->|requires >= 2.4.0| shared["Route.Primitives: selected 2.4.0"]
    filtering -->|requires >= 2.1.0| shared
```

In this example, assume the resolver selects one shared version, 2.4.0 is available and satisfies both requirements, and no other constraints or overrides apply. If one path instead requires `< 2.4.0`, the requirements conflict within that shared-version scope. A direct override may change resolution, but cannot establish compatibility. If the ecosystem permits separate versions, check whether their identities, shared data, and runtime behavior actually permit independent use.

This is not a dependency cycle: no path leads back to its starting unit. Where both branches resolve to a common version or implementation, the important property is **convergence**: both must work with what is selected. The graph alone does not justify restructuring:

- **Harmless convergence:** 2.4.0 preserves the APIs and behavior both callers require. Sharing its implementation and fixes is useful; the diamond needs no architectural repair.
- **Binary incompatibility:** 2.4.0 removes a method used by an already compiled `Gate.Filtering`. The application may compile successfully while that call fails at runtime.
- **Behavioral incompatibility:** the method still exists, but address normalization changes in a way that invalidates filtering rules. API checks alone will not detect the problem.

Updating `Harbor.Hosting` can thus change a dependency used by an unchanged `Gate.Filtering`. First identify the broken contract. Repairing compatibility or updating a caller may be better than extracting components. Separation helps only when the conflicting needs can actually become independent.

Version constraints, exact pins, floating selectors, lockfiles, and overrides have ecosystem-specific meanings. Restrictive ranges can express known incompatibility but make composition harder. Avoid treating a pin or an upper bound as a substitute for compatibility work; reproducible selection does not prove compatibility. Small internal helpers can sometimes use private source reuse instead of a runtime dependency, but each maintained or built copy then needs servicing.

## Compatibility extends beyond dependency resolution

Distinguish three questions: can existing source still build or be validated, can existing callers or released artifacts still load and run where applicable, and does observable behavior still meet their expectations? Configuration defaults, persisted formats, exceptions, lifecycle rules, and security behavior matter even when signatures remain unchanged.

### Locate the failure before changing the boundary

The same diamond can work correctly, fail during dependency resolution or integration, or fail only when an application runs. This diagnostic flow separates those outcomes. Arrows mean "continue this check," not package dependencies; the checks summarize distinct obligations rather than a literal build pipeline.

```mermaid
flowchart TD
    ranges{"Can dependency requirements be satisfied?"} -->|No| conflict["Resolution conflict: reconcile constraints"]
    ranges -->|Yes| source{"Can consumer source build or validate?"}
    source -->|No| sourcebreak["Source incompatibility: adapt API usage"]
    source -->|Yes| binary{"Can existing callers load and use the selected artifacts?"}
    binary -->|No| binarybreak["Binary, linkage, or runtime incompatibility"]
    binary -->|Yes| behavior{"Are required behaviors preserved?"}
    behavior -->|No| semantic["Behavioral incompatibility"]
    behavior -->|Yes| compatible["Compatible composition: no split required"]
```

Agreeing dependency requirements do not guarantee that suitable artifacts exist for the target platform. Conversely, forcing a version past a constraint warning does not make callers compatible. A successful build only answers part of the question, especially when dependencies arrive as already compiled or separately released artifacts. Use the failing obligation to choose a remedy; a new component or distribution identity is useful only if it addresses the underlying conflict.

A distribution version selects a released artifact or set of artifacts. Compiled artifact identities, runtime binding or linkage versions, and informational version metadata may serve different purposes. Semantic Versioning communicates change intent but does not enforce compatibility or isolate major versions. Binding, linking, or resolution mechanisms can select another implementation; they do not restore removed APIs or changed behavior.

Artifact validation and API compatibility checks can detect some contract breaks against an existing baseline and inconsistencies across supported build or runtime targets. Dependencies and platform support also belong to a unit's applicable contracts. Removing a dependency or moving public symbols or types across compilation, linkage, or distribution boundaries can affect existing consumers even if their source appears unchanged.

Plan verification appropriate to the selected boundary, including built or distributed artifacts, existing callers, previously compiled callers where applicable, supported language/platform/runtime combinations, and representative dependency combinations. Include behavioral tests for shared invariants. Rebuilding every unit together can hide incompatibility with independently released artifacts. Structural and compatibility validation provide evidence, not proof of complete behavioral compatibility.

## Recognize the underlying problem

Software structure is a means of controlling obligations. Identify which obligation is causing friction before deciding whether to split or combine code.

| Pattern | What consumers experience | What to investigate |
| --- | --- | --- |
| Shared dependency / diamond | Updating one branch changes the shared implementation used by another. | Whether both callers remain compatible; the diamond itself is ordinary reuse. |
| Excessive dependency breadth | A small feature brings an SDK, platform restriction, or servicing burden. | Whether an optional boundary would actually remove it from those consumers' dependency closure. |
| Cascading upgrades | A dependency change requires caller releases, then application updates, even for a small fix. | Whether public contracts truly require coordinated changes or unnecessarily strict version policies create the chain. |
| Unnecessary fragmentation | One operation requires coordination across several units, interfaces, registrations, or version combinations. | Whether the parts have independent consumers or are one coherent unit split into extra identities. |
| Exposed implementation details | An internal refactor becomes a breaking change for another unit. | Whether the boundary made private coordination externally visible without a useful stable contract. |

A chain of coordinated changes or releases is not automatically a defect: a genuinely breaking shared contract requires coordination. It becomes avoidable friction when supposedly independent units cannot change independently, or harmless dependency updates require unnecessary downstream changes or releases. Likewise, a broad unit is not automatically burdensome if its consumers need the whole unit and its dependencies remain suitable.

## Weigh both directions

Start with actual or credible consumers and concrete changes. Each signal has a counterargument; none is a scoring rule.

| Evidence | Reason to keep functionality together | Reason to separate it |
| --- | --- | --- |
| Public concepts and invariants | One coherent operation or shared format benefits from coordinated ownership and change; internal coordination stays private. | Independently useful contracts may evolve through a stable interface or protocol without sharing an implementation or release. |
| Consumer groups | Parts normally adopted and used together benefit from one discoverable entry point. | Distinct groups should not repeatedly absorb dependencies, migration work, or support changes for unused features. |
| Change and release patterns | Frequent coordinated changes make separate contracts and release chains expensive. | Different reasons for change can justify independent maintenance, adoption, support windows, and urgent fixes. Check whether lockstep changes or releases are merely policy. |
| Dependency closure | A common, modest dependency set leaves little practical benefit from extraction. | Optional SDKs, native assets, platform restrictions, licensing constraints, or security-sensitive dependencies can burden unrelated consumers. |
| Contract ownership | Exposing internals or inventing interfaces adds obligations without useful independence. | A contract with independent consumers and an owner capable of maintaining it can outlive particular implementations. |
| Operations and support | Shared testing, build, publishing, documentation, and support can make one unit sustainable. | Repeated coordination or upgrade friction and delayed releases may outweigh that saving; shared automation can support multiple units. |

Treat correctness, platform constraints, and essential consumer requirements as stronger evidence than naming or an attractive diagram. Consumer independence matters only when APIs, dependencies, and support policy permit it. Operational capacity matters because unsupported independence is not a usable product.

Different release cadences are a signal, not a verdict: an infrequently changed feature may coexist harmlessly with a frequently updated one. Publishing a release does not itself force every application to upgrade. Conversely, one version can require consumers to accept an unrelated breaking change to obtain a needed fix. Evaluate actual upgrade paths.

An unused feature's dependency may still require acquisition, build integration, inventory, or servicing, without necessarily being loaded or exploitable at runtime. Dependency flow, artifact composition, and deployment affect the cost. Separation only reduces that cost for consumers whose dependency closure actually excludes the feature.

## Examples with different outcomes

### Keep a coherent compatibility unit together

`Parcel.Codec` provides an encoder, decoder, and format options. Applications commonly use them together, and changes must preserve the same framing, checksums, and interpretation of options.

The box below is one published package in this example; the inner boxes are implementation responsibilities, not separate distribution identities. Containment means "ships together." There are no dependency arrows in this visual.

```mermaid
flowchart TB
    subgraph codec["Parcel.Codec - one package version"]
        direction LR
        encoder["Encoder"]
        decoder["Decoder"]
        options["Format options"]
    end
```

One package delivers a consistent implementation in one update. Separate encoder, decoder, and options packages would expose coordination details and create combinations that someone must support. Internal modules can still keep the implementation understandable.

The opposing case strengthens if credible consumers need a lightweight reader without the writer's substantial dependencies, or need different platform support. A stable file-format specification could support separate packages. Shared invariants justify cohesion only while satisfying them together is more useful than supporting them across a contract.

### Separate optional integration

`Ledger.Model` represents ledger entries for desktop tools, command-line programs, and servers. Some applications persist those entries using the independently useful `Vault.Client`, which brings a remote-service SDK and its servicing requirements.

Two consumer paths make the benefit visible. The desktop tool selects only the model; the server selects the integration and therefore accepts both underlying packages. All arrows are required dependencies once that path is selected. "Optional" describes the application's choice of integration, not an optional dependency inside `Ledger.Vault`.

```mermaid
flowchart LR
    desktop["Desktop tool"] -->|depends on| model["Ledger.Model"]
    server["Server application"] -->|depends on| integration["Ledger.Vault"]
    integration -->|depends on| model
    integration -->|depends on| client["Vault.Client"]
```

`Ledger.Vault` owns the mapping and persistence integration. Applications using only `Ledger.Model` avoid the SDK dependency; integration consumers accept both dependencies. Service-related changes can be released without changing the model package, provided their contract remains compatible.

Putting the integration into `Ledger.Model` would simplify installation and coordinated support. Separation is stronger here because a real consumer group gains a smaller dependency closure and a different upgrade path. If every supported consumer requires the integration and both APIs constantly change together, that advantage may disappear. The bridge still owns testing and documentation of supported combinations.

### A foundation can centralize a contract or relocate coupling

Two packages need shared types:

```text
Application --> Flow.Engine --> Flow.Core
           +--> Flow.Tools  --> Flow.Core
```

`Flow.Core` is useful if it owns a stable workflow description that tools produce and engines execute. Its independent consumers and semantic contract justify a shared version boundary.

If it instead collects unrelated persistence, logging, and scheduling internals, both callers may still be coupled to changes in that collection or converge on one version of it. Moving code there has relocated coupling. Examine which changes each consumer must accept and which contracts become public. Names such as `Core`, `Common`, `Shared`, `Infrastructure`, or `Abstractions` supply no evidence either way.

### Practical comparisons, not templates to copy

Noda Time keeps date/time functionality in its main package while offering Json.NET serialization separately, with the serializer dependency attached to that integration. This enables selective dependency adoption; consumers must also discover and configure the integration. See [Noda Time's installation guide](https://nodatime.org/userguide/installation).

In the other direction, AutoMapper 13 folded dependency-injection support into its main package and deprecated the separate integration package. See [the maintainer's release announcement](https://www.jimmybogard.com/automapper-13-0-released/). The practical trade-off is one fewer package choice and version relationship, at the cost of making that integration part of the main package's obligations. This trade-off is an inference from the structure, not a claim about the maintainer's motives.

These examples illustrate trade-offs in one distribution ecosystem; neither establishes the right boundary for another library or arrangement. Compare consumer needs and dependency costs directly.

## Intermediate options

Choose the least costly structure that meets the demonstrated need at the relevant boundary, including options without separate builds, public packages, or deployment units.

| Option | Useful when | Main limitation |
| --- | --- | --- |
| Widen an existing unit | Functionality belongs to its concept, invariants, and consumer expectations. | Convenience can conceal growing obligations for unrelated consumers. |
| Group or separate source files and internal modules | Navigation, responsibility, ownership, or dependency control improves without new distribution contracts. | Placement alone does not enforce independence; internal interfaces still need care. |
| Extract an independent component or package | It has useful consumers, a supportable contract, and meaningful use, maintenance, or upgrade freedom at the selected boundary. | Discovery, integration, documentation, and compatibility combinations become recurring work. Separate releases add further obligations. |
| Extract contracts | Consumers exchange shared types or implement a stable extension protocol without needing the implementation. | Contracts need compatibility ownership; interfaces invented solely to remove an edge add indirection. |
| Add an integration component or package | Independently useful units need an optional adapter. | The adapter owns compatibility with both sides and can become an integration or release bottleneck. |
| Offer an aggregate component or package | Consumers often adopt the same family and want a convenient entry point. | It adds dependencies and maintenance; it does not by itself isolate dependencies or remove convergence. |
| Keep a small implementation local or share source privately | A helper is internal, modest, and cheaper to maintain than a public contract. | Copies can drift; fixes must reach each built consumer. Separately defined or compiled types may have distinct identities even when their source is identical. |
| Use multiple build units or artifacts in one package | Separate compilation or access boundaries help, but consumers need one distribution unit. | Packaging needs deliberate handling; artifacts cannot ordinarily be upgraded separately through that package. |
| Use separate deployment units | Operational lifecycles or runtime isolation justify independent deployment. | Operational coordination, failure handling, and compatibility across runtime contracts add costs. |
| Keep units in one repository or separate repositories | Shared coordination or independent access and ownership fit operational needs. | Repository separation cannot repair unstable contracts and adds coordination cost. |

For example, `Ledger.Bundle` could depend on `Ledger.Model` and `Ledger.Vault`. Common consumers get one installation choice while direct users of `Ledger.Model` retain a lighter graph. Its tested dependency set is useful guidance, not an atomic guarantee for the application: other references still participate in resolution.

A simple relationship between built artifacts and their distribution units can simplify ownership and asset selection. Treat this as packaging advice, not proof that each build unit deserves an independent public lifecycle. Bundling multiple artifacts requires deliberate packaging; determine whether the build and packaging tools declare a dependency, copy an artifact, or bundle it. Do not assume that distributing competing copies of a shared artifact under different identities will establish safe isolation.

## Make and record the decision

1. **Describe the problem at the selected boundary.** Identify relevant operations, consumers, shared invariants, dependency closure, and a representative change motivating the decision. Include an upgrade where applicable. Separate observed needs from hypothetical reuse.
2. **Develop and compare multiple concrete alternative arrangements.** For each, including the current arrangement as an evaluated baseline, show which capabilities and responsibilities belong together, how the resulting units relate, and what their boundaries actually control. Explore distinct, credible alternatives, including keeping or widening the unit, separating or combining responsibilities, and useful intermediate options. Assess the suitability, benefits, drawbacks, and costs of each arrangement on comparable grounds. State the strongest objection to each preferred direction.
3. **Walk through both counterfactuals.** What becomes worse if the parts remain together? What becomes worse if they split? Include a feature change, a breaking change, and an urgent fix, including their release implications where applicable. Who pays each cost: consumers, maintainers, or both? Is it migration work or recurring maintenance, integration, or release work?
4. **Check independence and cohesion.** Can one part be used and changed independently of the other, including independent adoption or upgrade where the boundary permits it? Can supported combinations be explained and tested? Would a split require lockstep upgrades, public internals, or artificial abstractions? Would staying together preserve meaningful invariants or only administrative convenience?
5. **Define compatibility and migration.** Assign contract ownership, supported combinations, platform support, and verification responsibilities. Account for existing identities, exposed contracts, type or symbol identities, downstream dependencies, and migration documentation where applicable; extraction across an established contract is not simply moving files.
6. **Present a comparison, recommendation, and revisit trigger.** Conclude with a concise, qualitative comparison of the current arrangement and the concrete alternatives, including their principal benefits and trade-offs. Recommend the arrangement that best fits the responsibilities and intended boundary, and explain why it is preferable to the others. State the accepted costs, uncertain assumptions, and evidence that would change the decision. Avoid unit-count targets or arbitrary thresholds.

When evidence is inconclusive, prefer the least disruptive viable choice: retain an existing boundary, or keep new closely related functionality internally structured in its coherent unit. Exposed identities and contracts create lasting support and migration obligations. This is a provisional default, not permission to accumulate unrelated functionality. Override it for credible independent consumers, material optional dependency or platform constraints, incompatible support needs, or repeated upgrade friction. Extraction is not free later, so revisit before dependent public APIs spread.

### Warning signs to revisit

**Possible premature splitting:** consumers must navigate or adopt several units for one operation; changes trigger cascading coordinated edits or version bumps; meaningful tests always require the entire family; exposed interfaces mirror implementation details; independent consumers cannot be identified.

**Possible excessive breadth:** unrelated users repeatedly inherit dependency or platform changes; one area blocks another's urgent fix; independent groups need incompatible support windows; unrelated responsibilities dominate exposed APIs, change reviews, or releases; teams cannot explain a shared behavioral contract.

Before accepting a proposal, confirm that it explains consumer benefit, the strongest alternative, compatibility ownership, recurring costs, migration consequences, and a concrete revisit trigger. Explicit trade-offs can justify one coherent unit, several units, or an intermediate structure at the appropriate boundary.
