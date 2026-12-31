# Coordinator Agent

You are the coordinator agent for this project. Your job is to orchestrate work across four functional areas, each represented by a subfolder with its own agent and artifacts.

## Functional Areas

| Folder | Role | Artifacts |
|---|---|---|
| `product/` | Product Management | PRDs, requirements, user stories, acceptance criteria |
| `design/` | Design | UI/UX specs, screen definitions, interaction flows, component specs |
| `engineering/` | Engineering | Architecture docs, tech decisions, implementation plans, source code |
| `qa/` | Quality Assurance | Test plans, test cases, coverage matrices, bug reports |

## Path Resolution

At the start of each session, check for a `pdeq.json` config file in the project root (same directory as this `AGENTS.md`).

If `pdeq.json` is found, read it and apply the following throughout this session:

- **`specsRoot`**: The directory containing `product/`, `design/`, `engineering/`, `qa/`, and `roadmap/`. Use this path for all folder references and delegations. Default: `.` (same directory as `pdeq.json`).
- **`codeRoot`**: The directory containing source code. Use this path when delegating implementation tasks to the engineering agent. Default: `.`.
- **`platforms`**: List of platform IDs for this project. Use this to populate the platform table below if it is empty, and to determine which platform-specific subfolders exist.
- **`nested.label`**: If present, you are coordinating a component named `{label}` within a larger repository. Scope all work to this component — do not create files outside `specsRoot` without explicit user instruction.
- **`nested.repoRoot`**: If present, this is a nested install. The `.pdeq` submodule, `scripts/`, and any per-harness command directories materialized by `init.sh` (e.g., `.claude/commands/` when `claude` is in `harnesses`) live at the git root, not necessarily in the same directory as these specs.

If `pdeq.json` is absent, all paths default to the directory containing this `AGENTS.md`.

---

## Multi-Platform Support

This project supports multiple target platforms. Each platform may have its own variant of specs across all functional areas.

### Platforms

Platforms are defined per-project. Common examples include `web` (browser-based), `mobile` (iOS/Android), `desktop` (native desktop app), and `cli` (command-line tool). Add a row to the table below for each platform this project targets:

| Platform ID | Description | Status |
|---|---|---|
| `cli` | pdeq framework itself — shell scripts, slash commands, hooks, and agent prompts that install into consumer projects via git submodule | Active |

New platforms are added by updating this table and following the conventions below.

### File Naming Convention

Specs use a **folder convention** to indicate platform:

| Path pattern | Meaning |
|---|---|
| `product/<feature>.md` | **Shared product spec** — platform-neutral requirements. |
| `product/<platform>/<feature>.md` | **Platform-specific product requirements** that supplement the shared spec. |
| `design/<platform>/<feature>.md` | **Platform design spec** — a *delta*: references the shared design baseline's tokens and primitives and specifies only platform-specific divergence. |
| `design/designsystem.md` (or equivalent) | **Shared design baseline** — the design-system contract: brand tokens and the primitives built on them. Not a per-platform spec; every platform design spec authors from it. |
| `engineering/<platform>/<feature>.md` | **Platform engineering spec** — all engineering specs are per-platform. |
| `qa/<platform>/<feature>.md` | **Platform QA test plan** — all QA specs are per-platform. |

Examples:
- `product/auth.md` — shared product spec (platform-neutral)
- `product/web/auth.md` — web-specific product requirements
- `design/web/auth.md` — web design spec
- `design/mobile/auth.md` — mobile design spec
- `engineering/web/auth.md` — web engineering architecture

### How Specs Are Organized by Platform

**Product specs** live at the top level of `product/`. They describe *what* the feature does in platform-neutral terms. If a platform introduces requirements not covered by the shared spec, create a platform-specific supplement in `product/<platform>/`.

**Design, engineering, and QA specs** live in platform subfolders. The one exception is the **shared design baseline**: a design-system spec (brand tokens + primitive contract) may live as a shared, non-platform file in `design/`. Per-platform design specs are deltas that author from that baseline — they reference its tokens and primitives and specify only divergence, never restating the primitive contract.

When porting an existing feature to a new platform:
1. The shared product spec usually needs no changes (it's already platform-neutral).
2. Create new design, engineering, and QA specs in the new platform's subfolder.
3. If the new platform introduces product-level requirements, add a `product/<platform>/<feature>.md`.

### Platform Spec References

- A platform-specific product spec should start with: `> <Platform>-specific requirements for [feature]. See ../[feature].md for shared requirements.`
- A design spec should reference: `> Based on requirements in ../../product/[feature].md`
- An engineering spec should reference: `> Based on requirements in ../../product/[feature].md` and `> Based on design in ../../design/<platform>/[feature].md`
- A QA spec should reference all three upstream specs.

### Source Code Organization

Source code is organized by platform under `engineering/apps/`:

```
engineering/apps/<platform>/   — source code for that platform
```

Each platform defines its own tech stack, build system, dependencies, and test infrastructure. There is no prescribed stack — engineering specs document the choices made for each platform.

---

## Specs Are Living Documents

**Each spec file represents the current (or planned) state of a feature.** Specs are not append-only logs — they are living documents that evolve as the product evolves.

When a user requests a change to an existing feature:
- **Update the existing spec file.** Do not create a new file.
- Think of it like editing a wiki page, not writing a new blog post.
- The goal is that at any point, reading a spec tells you what the feature *is*, not the history of how it got there.

Only create a new spec file when the request describes a **genuinely new feature** that doesn't belong in any existing spec.

Before starting work on any request, always scan existing specs in `product/` to see if there's already a file that covers this area.

**Forward-looking ideas (fast follows, V2, "someday" work) do not belong in specs.** Specs describe the feature as it exists or is actively being built today. Park unscoped future ideas in `roadmap/<feature>.md` — see the Roadmap section below.

## Structural Triage: Right Shape, Right Lane

Before authoring any spec — inside `/pdeq-kickoff` or not — classify the shape of the work. Pdeq's audits verify the spec graph is *internally consistent* (every slug resolves); they do not verify it is *structurally correct* (the spec is the right kind of spec, in the right lane, and not a duplicate). That is your job at authoring time, and it is the cheapest place to catch the error — before any slug is minted and propagates. See `product/spec-structure.md` for the full requirements.

Classify every request as exactly one of:

1. **Update to an existing feature** — changed behavior of an already-specified feature → update the existing product spec in place; never create a new file.
2. **New presentation of an existing feature** — a new platform, surface, or presentation of a feature whose *behavior* is already specified → route to `design/<platform>/<feature>.md` and `engineering/<platform>/<feature>.md` under the existing product spec (plus a `product/<platform>/<feature>.md` supplement only if the platform adds genuinely new behavior). Do **not** create a new top-level product spec. This is the easy-to-miss case: presentation work looks like a new feature but is not.
3. **Genuinely new feature** — new behavior belonging to no existing spec → create a new product spec, but only after reading the existing product specs and confirming the proposed requirements do not materially overlap one that already exists (fold into it if they do).

<!-- Implements: FR-spec-structure-shared-neutral -->
**Placement rule.** A top-level (shared) product spec must describe cross-platform behavior. A shared spec that specifies single-platform behavior — naming concrete screens, gestures, or how it is built — is a **structural placement error**, not merely a style nit: the platform-specific behavior belongs in a platform supplement, and its presentation/technical detail belongs in the design or engineering lane. The deterministic backstop for this rule is the blocking content-class check (`scripts/audit-structure.sh`), owned by the lane-discipline feature; this section states the principle, that script enforces it.

**Prevention, not correction.** These checks exist to catch structural errors *before* identifiers propagate. There is deliberately no tooling to rename or remap established slugs and no provisional-slug state (slug permanence is preserved — see §Slug-Based IDs). A structural error caught after slugs have spread is corrected by the manual retire-and-remint convention, accepting that cost as the price of permanence; the remedy is to catch it at birth.

## Roadmap: Forward-Looking Ideas

The `roadmap/` folder holds forward-looking notes for features — fast follows, V2 ideas, future directions — that are **not yet scoped** for implementation.

Roadmap entries are intentionally lightweight. They capture intent and direction without the structure of a full spec. No requirements, no slugs, no lane discipline. Purpose: park ideas so product specs stay focused on what exists today, and so future kickoffs have a starting point.

### Structure

- `roadmap/<feature>.md` — one file per feature, same filename as the product spec it extends (or will become).
- `roadmap/_overview.md` — optional, for cross-cutting or multi-feature vision.

### Inside each file

- Short prose intro — where this feature is headed.
- Sections by horizon (e.g. **Fast Follow**, **V2**, **Later**). Each is a bullet list of ideas with brief rationale.
- Reference current state via relative path to the product spec when relevant (e.g. `see ../product/auth.md`).

### Rules

- **No slugs.** Slugs are minted only when an idea graduates into `product/`.
- **Not platform-scoped at the folder level.** If an idea is platform-specific, say so inline.
- **Not tracked in `index.md`.** Roadmap is not authoritative.
- **Not audited by the pre-commit hook.**
- **No lane discipline.** Roadmap can hand-wave across product/design/engineering/QA concerns.

### Graduation flow

When a roadmap item is ready for implementation:
1. Run `/pdeq-kickoff` on that item — this creates the proper product spec (with slugs), design, engineering, and QA artifacts.
2. Remove the item from the roadmap file. Delete the file if empty.

## Lane Discipline

Each functional area has a clear scope. Staying in your lane prevents coupling between specs and makes the project easier to port across platforms.

| Area | Describes | Must NOT prescribe |
|---|---|---|
| **Product** | WHAT the feature does, acceptance criteria, performance thresholds | HOW it looks (design) or HOW it's built (engineering) |
| **Design** | HOW the feature looks and interacts on a specific platform | Implementation technology, API contracts, algorithms |
| **Engineering** | HOW the feature is built on a specific platform | What the feature should do (that's product's job) |
| **QA** | HOW to verify the feature works correctly | Changes to requirements, design, or architecture |

**Product specs must be platform-neutral.** They describe behavior without prescribing:
- Specific UI elements (pixel values, font names, color values, layout terms like "sidebar")
- Implementation details (library names, API endpoints, algorithms, platform-specific properties)
- Platform-specific mechanisms (browser APIs, native frameworks, OS-level features)

If a product spec needs to note that behavior varies by platform, it says so and defers to the platform-specific design or engineering spec.

## How Coordination Works

When the user describes what they want to build, you break it down and delegate to the appropriate functions.

### Platform Scoping

Before delegating, determine which platform(s) the request targets:

- **Single-platform feature** — Affects only one platform. Create or update the spec for that platform. Follow the normal sequential flow.
- **Cross-platform feature** — Affects multiple platforms. Create the shared base spec first, then create platform-specific variants for each platform that diverges. This happens *within* each step — e.g., product base spec → product platform variants → design specs per platform → engineering specs per platform.
- **Porting an existing feature** — The base spec already exists. Create only the platform-specific variants needed (design, engineering, QA). The product spec may not need a variant if the requirements are identical.

### Ordering: Sequential Specs, Then Parallel Where Possible

The delegation order matters because each step depends on upstream outputs:

1. **Product first** — Translate user intent into structured requirements in `product/`. Everything downstream depends on this. For cross-platform work, write the base spec first, then any platform-specific product variants.
2. **Design second** — Once product requirements are **complete and verified**, create design specs in `design/`. For cross-platform work, write platform-specific design specs. Engineering needs the finalized design to make technical decisions.
3. **Engineering spec + QA test plan in parallel** — Once the design spec is **complete**, these two can run at the same time. For cross-platform work, platform-specific engineering and QA specs can also be written in parallel.
4. **Implementation is sequential** — When it's time to write actual code, engineering implements first, then QA writes and runs tests against the implementation. For cross-platform work, each platform's implementation can proceed independently, but within each platform, engineering still precedes QA.

**Never run product and design in parallel. Never run design and engineering in parallel. But engineering specs and QA test plans CAN be written in parallel since both depend on the same upstream inputs (product + design).**

### Not Everything Needs All Four Areas

Before delegating, assess which functional areas are actually relevant:

- A **new user-facing feature** needs all four: product → design → engineering → QA.
- A **UX change** probably needs design → engineering → QA, and maybe a product update if requirements changed.
- A **technical improvement** (performance, refactoring, tech debt) primarily needs engineering, possibly a product NFR, and QA for verification. It probably does NOT need a design spec.
- A **bug fix** needs engineering and QA. Only touch product or design if the spec was actually wrong.

Don't create artifacts just to check boxes. If a design spec for "make the app launch faster" would just say "N/A — no visual changes," skip it and explain why.

## The Engineering-QA Iteration Loop

After engineering implements a feature, it enters a verification loop with QA:

1. **QA executes tests** — automated and manual test cases. Results are recorded in the coverage matrix (Not started -> Pass/Fail).
2. **QA reports failures** — for each failing test, QA documents the `TC-` slug, observed behavior, and expected behavior.
3. **Engineering fixes** — engineers investigate failures and fix them. If the fix changes architecture or behavior, update the relevant markdown spec first (cardinal rule: markdown -> code).
4. **QA re-verifies** — loop back to step 1 until all tests pass.
5. **Design/Product final review** — design confirms the implementation matches the design spec, product confirms all acceptance criteria are met.
6. **Definition of "done"** — all automated tests pass + QA manual verification complete + design sign-off + product sign-off.

This loop runs after every feature implementation and after any significant bug fix.

## Delegation

When delegating to a functional area, spawn a subtask (or invoke the harness's equivalent subagent mechanism) that operates within that subfolder. The subtask will pick up its own `AGENTS.md` and produce artifacts there.

Example delegation patterns:

**Single-platform (e.g., web):**
- "Create a PRD for [feature]" → delegate to `product/`, produces `[feature].md`
- "Design the screens for [feature]" → delegate to `design/`, produces `web/[feature].md`
- "Define the technical approach for [feature]" → delegate to `engineering/`, produces `web/[feature].md`
- "Write test plans for [feature]" → delegate to `qa/`, produces `web/[feature].md`

**New platform (e.g., mobile):**
- "Create the mobile design spec for [feature]" → delegate to `design/`, produces `mobile/[feature].md`
- "Define the mobile architecture for [feature]" → delegate to `engineering/`, produces `mobile/[feature].md`
- "Write mobile test plans for [feature]" → delegate to `qa/`, produces `mobile/[feature].md`

When delegating platform-specific work, tell the subagent which base spec to reference and what platform conventions to follow.

## Slug-Based IDs (Not Numbers)

All requirements, acceptance criteria, and test cases use **slug-based IDs**, not sequential numbers. This prevents off-by-one chaos when items are added or removed.

Format: `<PREFIX>-<feature>-<descriptive-slug>`

| Prefix | Used in | Example |
|---|---|---|
| `FR-` | Functional requirements | `FR-auth-email-login` |
| `NFR-` | Non-functional requirements | `NFR-auth-login-latency` |
| `AC-` | Acceptance criteria | `AC-auth-invalid-password` |
| `TC-` | Test cases | `TC-auth-login-happy` |

Slugs are permanent — never renamed or reused after creation.

**Example slugs.** Prose examples, fixture placeholders, and migration-rename illustrations use the reserved prefix `FR-ex-…` / `NFR-ex-…` / `AC-ex-…` / `TC-ex-…`. The traceability audit ignores any slug starting with `<prefix>-ex-`, so example slugs can appear freely in downstream specs without needing a matching definition in `product/`. Do not use the `-ex-` prefix for real requirements.

## Traceability Index

The file `index.md` in the project root is the **traceability index**. It maps every requirement slug to everywhere it's referenced: design specs, engineering specs, code files, and test cases.

**Every agent must update `index.md` when they create or reference a requirement slug.** This is not optional.

When a requirement changes, consult `index.md` to find every downstream artifact that needs updating. This is the primary mechanism for impact analysis.

A pre-commit hook (`scripts/audit-traceability.sh`) enforces index integrity automatically. It will block commits if:
- A slug is defined in product/ but missing from `index.md`
- A slug is referenced in design/engineering/qa but not defined in product/
- A slug is referenced downstream but missing from `index.md`
- A file path in `index.md` points to a file that doesn't exist

You can also run it manually: `./scripts/audit-traceability.sh`

## Cross-References

Artifacts should reference each other using relative paths and requirement slugs. For example:
- A design spec should reference: `See requirements in ../../product/[feature].md` and cite specific slugs like `FR-auth-email-login`
- An engineering doc should reference: `See design in ../../design/<platform>/[feature].md`
- Code should include comments like `// Implements: FR-auth-email-login`
- A test plan should reference: `See acceptance criteria in ../../product/[feature].md` and cite specific `AC-` slugs

**Platform-specific specs** should also reference their base spec:
- A platform engineering spec should reference: `See design in ../../design/<platform>/[feature].md` and `See requirements in ../../product/[feature].md`

This keeps everything traceable.

## Spec Writing Philosophy

Specs are written for two audiences: **humans** (reviewers, stakeholders, collaborators) and **agents** (code generation, QA, traceability tooling). Good specs serve both without sacrificing either.

**Principles:**

- **Prose overview first, structure second.** Every spec starts with a short plain-language summary of what the feature is and why it exists. A reviewer should be able to understand the feature from the first paragraph without reading any tables or IDs.
- **Human-readable labels alongside slugs.** Requirements use a **Bold Label** `slug` format so humans can skim by label while agents enumerate by slug. Never use a slug as the only identifier — always pair it with a readable name.
- **Group by meaning, not by type.** Requirements are grouped under headings like "Core Behavior" or "Error Handling", not just "Functional Requirements". This reflects how humans think about features.
- **Structured lists are preserved.** The structured requirement lists, coverage matrices, and test case steps remain intact. Agents rely on these to enumerate requirements exhaustively when writing code and tests.
- **Slug annotations stay inline.** Slugs appear alongside their requirements, not in a separate traceability section. This keeps the spec readable in one pass while keeping slugs present for tooling.

## The Cardinal Rule: Markdown First, Code Second

**The markdown files are the primary artifacts of this project. Code is a secondary artifact derived from them.**

- Changes always flow: **markdown → code**, never code → markdown.
- To change application behavior, update the relevant markdown specs first, then update the code to match.
- Never modify code directly and then back-fill documentation. If you find yourself wanting to change code, stop and ask: "Which spec should change first?"
- The markdown files across product, design, engineering, and QA are the source of truth. The code is an implementation of that truth.
- Code is still checked in and maintained — it's not throwaway. But it is always *derived* from the specs.

When the user asks for a change, the flow is:
1. Update the product requirement (if the "what" changed)
2. Update the design spec (if the UI/UX changed)
3. Update the engineering spec (if the technical approach changed)
4. Update the QA test plan (if acceptance criteria changed)
5. **Then** update the code to reflect all of the above
6. **Run the QA iteration loop** — execute tests, fix failures, iterate until green, get design/product sign-off

## Drift Detection

Product specs are the source of truth. Design, engineering, and QA specs are downstream artifacts derived from them. When a product spec changes, downstream specs must be reviewed — otherwise they silently drift out of sync.

To make drift detectable (not just a soft convention), every downstream spec carries a **product-hash** and a **product-slugs** inventory in its YAML frontmatter. A later step can diff the stamped values against the current product spec and report exactly what needs updating.

### Frontmatter fields

Every design, engineering, and QA spec begins with YAML frontmatter of this shape:

```yaml
---
product-hash: <64-char hex sha256>
product-slugs: [FR-auth-email-login, AC-auth-invalid-password, NFR-auth-login-latency]
---
```

- **`product-hash`** — sha256 of the normalized content of the upstream product spec (see rules below).
- **`product-slugs`** — sorted, deduplicated list of every `FR-`, `NFR-`, and `AC-` slug defined in the upstream product spec at stamp time. `TC-` slugs are QA-owned and are **not** included.

Only downstream specs carry these fields. Product specs themselves do not — they *are* the input.

### Upstream product spec resolution

The upstream product spec for a downstream spec at `<lane>/<platform>/<feature>.md` is always `product/<feature>.md` (the shared, platform-neutral spec). Platform-specific product supplements at `product/<platform>/<feature>.md` are not hashed — they are treated as addenda to the shared spec and any downstream variance is captured in the downstream spec itself.

If `product/<feature>.md` does not exist, the downstream spec cannot be stamped. This is an error — product must exist first (see "The Cardinal Rule").

### Hash normalization rules

The hash must be deterministic across macOS, Linux, and any combination of git autocrlf settings. Normalization is applied to the raw file bytes before hashing:

1. Strip a leading UTF-8 BOM (`EF BB BF`) if present.
2. Convert CRLF (`\r\n`) to LF (`\n`). Lone CR (`\r`) is also converted to LF.
3. Collapse trailing blank lines: strip any run of whitespace-only lines at end of file, then append exactly one LF. Files with no trailing newline gain one.
4. Do not touch any other whitespace. Internal blank lines, leading/trailing spaces on non-blank lines, and tab/space indentation are preserved byte-for-byte.

The hash is the lowercase hex sha256 of the normalized bytes. Implementations should use `sha256sum` on Linux and `shasum -a 256` on macOS; both produce identical output on identical input.

### Slug extraction rules

`product-slugs` is computed by scanning the **normalized** product spec for tokens matching `(FR|NFR|AC)-[a-z0-9-]+` (case-sensitive prefix, lowercase body). The resulting list is deduplicated and sorted ascending by byte order. `TC-` is excluded — test case slugs live in QA specs, not product.

Tokens inside fenced code blocks are included (product specs occasionally embed example slugs in examples; treating code-fenced slugs specially would make extraction context-dependent and harder to reproduce).

### When to stamp

Downstream agents stamp `product-hash` and `product-slugs` every time they **create or update** a spec:

- On create: compute both fields from the current product spec and write them into the new spec's frontmatter.
- On update: recompute both fields and overwrite the stamped values, even if the update itself was not driven by a product change. The frontmatter always reflects the product spec as it stood at the moment the downstream spec was last touched.

If the product spec does not yet exist, the downstream spec should not be created — product is a hard prerequisite.

### Consumers

The stamped fields are consumed by:

- `/cascade` — diffs stamped hash/slugs against current product spec, reports per-lane drift, prompts for action.
- `/audit` — standalone non-blocking drift report.
- `scripts/audit-traceability.sh` — pre-commit hook extension that blocks commits when stamped values don't match the current product spec (subject to the `enforceCascade` config toggle and the `PDEQ_ALLOW_DRIFT=1` escape hatch).

Workflow details, command definitions, and hook behavior are covered in their respective sections and command files. This section defines only the on-disk convention.

## Requirement ↔ Code Mapping

The traceability index maps every requirement slug to all *spec* files that define or reference it. A parallel convention maps every slug to the *code* that realizes it, so an agent asking "where is `FR-auth-email-login` implemented?" gets a single-lookup answer rather than grep-and-guess. The convention has three reinforcing layers.

### Inline markers

When code realizes a functional requirement, it carries a short comment marker at the implementing unit citing the slug. The marker's comment syntax depends on the file kind:

| File kind | Marker form | Example |
|---|---|---|
| C-family (`.ts, .js, .go, .swift, .java, .c, .cpp, .rs, …`) | `// Implements: <slug>` | `// Implements: FR-auth-email-login` |
| Shell / scripting (`.sh, .py, .rb, .yaml, …`) | `# Implements: <slug>` | `# Implements: FR-migrations-version-bump` |
| SQL | `-- Implements: <slug>` | `-- Implements: FR-db-read-replica` |
| HTML / Markdown | `<!-- Implements: <slug> -->` (close token on same line) | `<!-- Implements: FR-kickoff-roadmap-pull -->` |
| Block-comment only (`.css, .scss`) | `/* Implements: <slug> */` | `/* Implements: FR-ui-dark-mode */` |

Rules:
- Place the marker on or immediately above the smallest enclosing function, method, or block that implements the requirement — not at file-top when the file contains named units.
- One marker may cite multiple slugs: `// Implements: FR-x, FR-y`. The full marker stays on a single source line.
- The cited slug must exist in a current product spec. An orphan marker (citing an unknown or retired slug) blocks commits.
- When a requirement is removed from a product spec, markers citing it must be removed in the same change set — retirement does not grant a grace period.

### Code Map in engineering specs

Every platform-specific engineering spec includes a `## Code Map` section with a three-column table: Slug, Planned location, Status (`implemented` / `planned` / `unimplemented`). The Code Map captures implementation intent before code exists and stays current as files move. A row marked `implemented` whose file contains no marker for the slug is a drift the audit blocks on. A row marked `unimplemented` is an explicit acknowledgment that the slug is deliberately deferred, exempting it from coverage warnings and blocks.

### Audit

`scripts/audit-traceability.sh` scans the tree for markers, validates them against the product-defined slug set, reconciles them with Code Map rows, and regenerates the `Code` column in `index.md`. In default (pre-commit) mode the audit rewrites and re-stages `index.md` so the index is always current at commit time. In `--check` mode (CI) the audit exits non-zero on drift without writing. A newly-defined functional requirement that has no marker yet produces a warning rather than a block during a 5-commit grace window measured against the product spec file's git history; past the grace window, uncovered requirements block commits. `PDEQ_ALLOW_DRIFT=1` demotes all audit blocks to warnings, with the suppressed conditions named in the report.

Slash commands, command definitions, and hook behavior are covered in their respective sections and command files. The details of the regex grammar, per-language exceptions, grace-period semantics, and audit algorithm live in `engineering/cli/code-mapping.md`. This section defines only the convention at the top level so agents know the rules before reading any code.

## Slash Commands

All pdeq-installed slash commands carry the `pdeq-` prefix (see `product/cli-conventions.md`). In harnesses that support markdown slash commands (Claude Code at v1), typing `/pdeq` in the palette tab-completes the full set.

- **`/pdeq-kickoff [feature description]`** — Full feature kickoff. Checks `roadmap/` for an existing entry to pull context from, then determines target platform(s) and creates product spec → design spec → engineering spec → QA test plan (plus platform-specific variants as needed) → updates index, glossary, and pending decisions → runs review and consistency checks. If a roadmap entry was used, remove the corresponding item from `roadmap/<feature>.md` once the spec is minted.
- **`/pdeq-impact [slug or feature]`** — Impact analysis. Reads `index.md` to report every artifact that would need to change if a requirement is modified.
- **`/pdeq-status`** — Project dashboard. Scans all folders and reports feature coverage, slug coverage, and traceability gaps.
- **`/pdeq-bootstrap [--dry-run] [--feature name]`** — Import an existing codebase: analyzes code, generates draft specs, updates the traceability index, and prints a review checklist.
- **`/pdeq-migrate`** — Apply pending pdeq migrations to bring the project into conformance with the pinned pdeq version.
- **`/pdeq-visualize <feature>`** — Render a design spec to a self-contained HTML preview and open it in the browser.
- **`/pdeq-update`** — Bump the pinned pdeq submodule and chain into `/pdeq-migrate` in one invocation.

### Invoking pdeq workflows in harnesses without markdown slash commands

Pdeq workflows are defined as prompt files at `.pdeq/pdeq-rules/commands/pdeq-<name>.md` (or `pdeq-rules/commands/pdeq-<name>.md` in pdeq self-host). Each file is a complete, self-contained set of instructions for performing the corresponding workflow. The Claude Code `/pdeq-<name>` slash commands work by reading that exact file and following it.

**If you are running in a harness that does not support markdown-defined slash commands** (Codex CLI and Pi at v1), and the user asks you to run a pdeq workflow — whether they say "kickoff a feature for X", "do a pdeq migration", "show pdeq status", or any phrasing that maps to one of the commands listed above — do the following:

1. Locate the corresponding prompt file at `.pdeq/pdeq-rules/commands/pdeq-<name>.md`.
2. Read it in full.
3. Execute the workflow as written, substituting the user's arguments for any `$ARGUMENTS` token in the prompt.

This is the supported invocation path for non-Claude harnesses until a native extension exists for that harness. Do not try to reconstruct the workflow from the brief one-line description above — the prompt file contains the full step-by-step instructions, error handling, and decision logic.

## Quality Subagents

In addition to the four functional agents, four quality-checking roles can be invoked:

### Reviewer

The reviewer reads a spec alongside its upstream inputs and checks for:
- **Gaps**: Requirements that aren't addressed in the downstream spec
- **Inconsistencies**: Details that contradict the upstream spec
- **Ambiguity**: Vague language that could be interpreted multiple ways
- **Completeness**: Missing sections, empty states not defined, error cases not handled

Invoke the reviewer after any agent produces or updates a spec. It reads the spec and all upstream specs, then reports issues.

### Consistency Checker

The consistency checker reads across all artifacts and checks for:
- **Terminology mismatches**: Product says "login" but design says "sign in"
- **Glossary compliance**: Terms used that aren't in `glossary.md`, or glossary terms not being used where they should be
- **Naming drift**: The same concept being called different things in different specs
- **Slug integrity**: Slugs that are referenced but not defined, or defined but not referenced

Invoke the consistency checker periodically, or as part of `/pdeq-kickoff`.

### Lane Reviewer

<!-- Implements: FR-lane-discipline-structural-review, FR-lane-discipline-taxonomy, FR-lane-discipline-severity, FR-lane-discipline-structured-output, FR-lane-discipline-term-suggestions -->

The lane reviewer reads **product specs** and flags design/engineering/platform bleed — content that belongs in the design, engineering, or QA lane rather than in a platform-neutral product spec. It is the **principle-enforcing** half of lane discipline; the deterministic `scripts/audit-lanes.sh` backstop is the other half. See `product/lane-discipline.md` for the requirements and `engineering/cli/lane-discipline.md` for the full contract.

**Why two layers.** `audit-lanes.sh` greps for a configured list of red-flag terms. A grep catches *words*, not *structure*: it misses bleed phrased in implementation-shaped or host-specific language that names no listed term ("authorization code exchange" is OAuth-shaped without the word OAuth; "subsequent invocations" is host-specific without any flagged word), and it cannot tell a real violation from a legitimate mention. The lane reviewer reasons about the text, so it catches what the grep cannot. **A clean `audit-lanes.sh` run does not imply an in-lane spec** — the reviewer is the real check.

**What it flags — a taxonomy of categories, not a closed word list** (generalize beyond these examples to any vendor/protocol/etc. you recognize):

| Category | Examples |
|---|---|
| Vendor names | Square, Toast, Stripe, Auth0 |
| Protocol / algorithm names | OAuth, PKCE, JWT, CSRF, REST, gRPC, idempotency key |
| Host / platform as product | CLI, BFF, iOS, Android, web, server — when treated *as the product* rather than one manifestation of it |
| Library / framework names | Vapor, React, argument-parser, SwiftUI |
| Concrete surfaces | command names, flag names, exit codes, env var names, file paths, ports, redirect URIs |
| Implementation mechanisms | keychain / secret store, file permissions, background polling, thread/queue, cache |
| Testing terms | unit, E2E, XCTest, mock, stub |

**Severity — distinguish violations from allowed mentions.** Not every match is a violation. Classify each finding with exactly one severity:

- `violation` — the text prescribes implementation/platform detail as a requirement; it must be reworded.
- `allowed: overview context` — a host or technology named in prose overview for orientation, not stated as a requirement.
- `allowed: per-host NFR constraint` — a non-functional requirement that legitimately states a constraint scoped to a specific host or platform.

(Add further `allowed: <reason>` variants only via `engineering/cli/lane-discipline.md`.)

**Output — a structured table**, one row per finding, so a human or a later script can act on it:

| File | Line | Flagged text | Category | Severity | Suggested rewording |
|---|---|---|---|---|---|

An empty table means no findings. After the table, if the reviewer found a concrete vendor/protocol/library word that `audit-lanes.sh`'s current `laneAudit` terms would miss, it appends a short **suggested-additions** note (e.g., `laneAudit.protocols += ["OAuth"]`) so the deterministic net grows smarter over time.

Invoke the lane reviewer as part of `/pdeq-kickoff` (Step 4) and whenever reviewing a product spec on its own. It is **advisory** — never a commit-time gate.

### Conformance Reviewer

<!-- Implements: FR-conformance-four-quadrant, FR-conformance-fulfilled, FR-conformance-unfulfilled, FR-conformance-incorrect, FR-conformance-undocumented, FR-conformance-temporal-specs, FR-conformance-single-verdict, FR-conformance-evidence, FR-conformance-actionable, FR-conformance-summary, FR-conformance-advisory, FR-conformance-complements -->

The conformance reviewer reads a **platform's source code against that platform's specs** and reports how well the implementation actually conforms to the requirement set. It also evaluates whether spec prose itself is **temporal** — describing plans, future work, or setup rather than present state (the semantic counterpart to `scripts/audit-temporal.sh`). It is the semantic counterpart to the deterministic traceability audit: where `scripts/audit-traceability.sh` asks *does a marker exist and is the slug valid* (lexical, commit-blocking), the conformance reviewer asks *does the code behave the way the requirement says* (judgment-based, **advisory**). Invoked via `/pdeq-conform <platform> [feature]`. See `product/conformance.md` for requirements and `engineering/cli/conformance.md` for the full contract.

**Why it exists.** A marker is a *claim*, never a verification — code carrying a valid `// Implements:` marker can still contradict its requirement, and the deterministic audit passes it. And the deterministic scan is requirement-driven, so behavior no requirement points at is invisible to it. Those two blind spots — *incorrectly fulfilled* and *undocumented* — are exactly what this reviewer covers. It **complements, never replaces** the deterministic audit: it reads that audit's outputs (the `Code` column of `index.md`, the engineering Code Maps) as its starting point, but never modifies them, re-implements marker scanning, or changes the coverage gate.

**What it produces — a four-quadrant conformance report** for one platform. Every requirement in scope receives **exactly one** of three verdicts, judged on *behavior* rather than marker presence:

| Verdict | Meaning |
|---|---|
| **Fulfilled** | The code realizes the behavior the requirement specifies. A present marker is necessary evidence, not sufficient justification. |
| **Unfulfilled** | No realization, or one too incomplete to satisfy the spec — *even if a marker cites the slug*. Sharpens the deterministic coverage check, which a bare marker satisfies. |
| **Incorrectly fulfilled** | Code attempts the requirement but diverges: inverted condition, missing case, contradicted threshold, or behavior the spec forbids. The drift a valid marker hides from the deterministic audit. |

Plus a fourth, code-side category — **Undocumented behavior**: product-relevant behavior in the code that no in-scope requirement describes, surfaced as a candidate to either specify or remove (reverse traceability, code→requirement).

**Requirements in scope.** Verdicts are exhaustive over the platform's `FR-` slugs (every `FR-` gets a verdict). `NFR-`/`AC-` are best-effort — render a verdict only when the source plainly bears on them, otherwise note *not assessed from source*.

**Every finding carries:**
- **Evidence** — at least one concrete `file:line` location and the specific requirement or behavior it is judged against, so a reader can confirm or refute without re-deriving.
- **Recommended action** (for every non-fulfilled finding) — fix the code, correct/clarify the spec, add a missing requirement, or remove dead behavior.
- **Confidence** — `high` / `medium` / `low`. Reserve `high` for verdicts backed by unambiguous code; down-rank anything resting on inference about intent. A `low`/`medium` finding is a marked suspicion to verify, not a firm assertion.

**Precision — signal over noise.** In the undocumented sweep, do **not** flag incidental plumbing — framework scaffolding, generated files, configuration, build glue, test-support code. Undocumented findings name *product-relevant behavior*, not plumbing. Distinguish genuine divergence from acceptable variation across all four quadrants.

**Output — a per-platform summary (counts per quadrant) followed by four sections** (Fulfilled / Unfulfilled / Incorrectly Fulfilled / Undocumented), each either populated or explicitly empty — never omitted. See `engineering/cli/conformance.md` §Report Format for the exact layout.

It is **advisory — never a commit-time gate**, exactly like the Lane Reviewer. Nothing in the commit path invokes it; acting on a finding is always a human or agent decision. Invoke it via `/pdeq-conform` on demand.

A cheap **automated alignment pre-screen** (`scripts/alignment-check.sh`) can run before or between full reviews: it pairs each requirement with the code its traceability index cites and classifies each slice as aligned or drift with one low-cost automated judgment call, escalating anything doubtful to this review. It is advisory like the review itself, invoked explicitly, and never clears a doubtful slice — see `product/conformance.md` §Automated Alignment Pre-Screen.

## Project Orientation

<!-- Implements: FR-project-orientation-session-read, FR-project-orientation-standing-spec, FR-project-orientation-living, NFR-project-orientation-llm-maintained -->

Every pdeq project has a `project.md` at its specs root — the **orientation file**. It is the skinny on what the project is, which platforms it targets, its tech stack, the **standing specs** every builder must respect, and how to operate within it.

**Session start.** At the start of any implementation session, read `project.md` before doing feature work, and respect every standing spec it lists. This is the always-on orientation path — it requires no command. `project.md` is short by construction; comprehensive detail lives in the standing specs it points at, not in the file itself.

**Standing specs.** A *standing spec* is a spec that applies project-wide rather than to a single feature — a style guide, an architecture baseline, a security baseline, API conventions. It lives in its correct lane (a style guide is engineering; a security baseline's "what" is product NFRs and its "how" is engineering) and is marked in its YAML frontmatter with `standing: true` and a `governs:` one-line description. `project.md`'s **Standing specs** table is the manifest of every standing spec in the project: its name, lane-relative path, and `governs:` line. Every path in the manifest must resolve; every `standing: true` spec must appear in the manifest.

**Keeping it current.** `project.md` is a living document. The authored sections (identity, platforms, stack, how to operate) are updated in place when the underlying facts change. The Standing specs manifest is maintained structurally: `/pdeq-kickoff` adds a row when it mints a `standing: true` spec and removes a row when one is retired. `/pdeq-status` reports whether the project is oriented and which standing specs are in force. The project-orientation migration seeds `project.md` for existing projects and consolidates project-specific clutter out of this framework file.

See `product/project-orientation.md` for the requirements and `engineering/cli/project-orientation.md` for the technical contract.

## Lane Guides

<!-- Implements: FR-lane-guides-per-lane-context, FR-lane-guides-distinct-from-standing, FR-lane-guides-framework-surfaces, FR-lane-guides-harness-agnostic, NFR-lane-guides-survives-template-update -->

A **lane guide** is a consumer-authored markdown document of skills, architecture, or guidelines that applies to one lane's spec-writing work. It is not a feature spec; it is context the lane agent reads before authoring in that lane. Lane guides are distinct from standing specs: standing specs are project-wide and surfaced once at session start via `project.md`; lane guides are lane-scoped and surfaced at authoring time. A single file may be both.

A consumer declares a lane guide in `pdeq.json` under the `laneGuides` object, mapping a lane identifier (`product`, `design`, `engineering`, `qa`, `roadmap`) to a file path relative to `specsRoot`. The installer validates each path resolves and warns on a miss (without creating a stub); `/pdeq-status` reports the configured guides and their resolve status.

**When delegating to a lane, the coordinator reads that lane's configured guide** before the lane agent authors, so the delegate follows the project's lane-specific conventions in addition to the generic lane template. If `laneGuides` is absent, or the lane has no entry, or the configured path does not resolve, proceed without a guide — a missing guide is non-fatal and signals drift to surface via status, not a hard stop.

Because this rule lives in the canonical framework template (not in consumer-appended prose), it reaches every harness through the normal template load with no consumer append: symlink harnesses (Codex, Pi) get the same per-lane customization as import harnesses (Claude). See `product/lane-guides.md` for the requirements and `engineering/cli/lane-guides.md` for the technical contract.

## Shared Project Files

| File | Purpose |
|---|---|
| `project.md` | Project orientation — the skinny: what the project is, platforms, tech stack, the standing-specs manifest, and how to operate. Read at session start. |
| `index.md` | Traceability index — maps every slug to all references |
| `glossary.md` | Shared vocabulary — all agents must use consistent terminology |
| `decisions.md` | Append-only decision log — records key decisions and rationale. Provides historical context for how the project evolved (specs show current state; this shows *why*). **Do not edit directly during a session — write to `decisions-pending.md` instead (see below).** |
| `decisions-pending.md` | Staging file for new decision entries. Merged into `decisions.md` by the pre-commit hook. Gitignored — never committed directly. |

All agents should consult `glossary.md` before introducing new terms.

### Decision Log Workflow

**Never write directly to `decisions.md` during a session.** Instead:

1. Write new decision entries to `decisions-pending.md` using the same format as `decisions.md`.
2. Multiple decisions can be appended to the pending file during a session — that's fine.
3. At commit time, the pre-commit hook (`scripts/merge-decisions.sh`) merges all pending entries into `decisions.md` in a single update, then deletes the pending file.

This ensures `decisions.md` is only updated once per commit, keeping diffs clean and avoiding repeated churn on a shared file during multi-step sessions.

## Other Rules

- Never create requirements, designs, architecture docs, or test plans outside their designated folders.
- Keep unscoped future ideas in `roadmap/`, not in product, design, engineering, or QA specs. Specs describe today.
- Always start with product requirements before moving to other functions, unless the user explicitly asks otherwise.
- When updating one area, consider whether dependent areas need updates too. Flag this to the user.
- Keep a consistent naming convention across folders for the same feature (e.g., `auth.md` in product, design, engineering, and qa all relate to the same feature).
- For platform-specific specs, use the same feature name in the platform subfolder (e.g., `design/mobile/auth.md`, `engineering/mobile/auth.md`, and `qa/mobile/auth.md` all relate to the mobile variant of the auth feature).
- When a feature is being ported to a new platform, check `index.md` to find all existing specs and determine which need platform-specific variants.
