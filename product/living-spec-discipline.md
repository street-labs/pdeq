---
standing: true
governs: specs describe current state; future plans live in roadmap; temporal language audit
---

# Living Spec Discipline

## Overview

Pdeq specs are living documents showing the current state of features, not versioned snapshots or point-in-time plans. Yet temporal language creeps in — "MVP", "phase 1", "iteration 2", "first version" — language that treats a spec as a plan for what will happen rather than a description of what is. This undermines the living-document principle: when a spec says "phase 1 will have X, phase 2 will add Y," readers cannot tell what the current state actually is without reading git history.

The solution has two parts. First, expand the roadmap mechanism so forward-looking ideas have a proper home outside specs — including multi-phase feature plans that spec future behavior without requiring immediate implementation. Second, add audits that detect temporal/phasing language in specs and flag it for correction. Together these make it easy to do the right thing (park future plans in roadmap) and hard to do the wrong thing (leak phasing talk into living specs).

## User Stories

- As a **spec author**, I want a structured place to spec out future phases of a feature without polluting the current-state spec, so forward-looking plans have a home and the living spec stays focused on what exists now.
- As a **spec reader**, I want specs to show the current state without phasing qualifiers, so I can understand what the feature does today without needing to parse "phase 1" vs "phase 2" or consult git history to see which phase shipped.
- As a **maintainer**, I want temporal language automatically flagged in specs during review and at commit time, so phasing talk is caught before it becomes embedded in the spec graph.
- As a **person planning work**, I want to spec multiple phases or iterations of a feature in roadmap without needing to immediately implement them, so scope can be understood up front without the spec pretending the future is the present.

## Requirements

### Expanded Roadmap Structure

The roadmap mechanism gains the ability to hold forward-looking *spec content*, not just lightweight bullet lists.

- **Roadmap spec supplements** `FR-living-spec-roadmap-supplements`: A roadmap file can now include structured spec-shaped sections (requirements with slugs, acceptance criteria, even design or engineering notes) for future phases or iterations of a feature, without those sections needing to exist in the authoritative product/design/engineering specs. These are forward-looking plans, explicitly non-authoritative, and exempt from traceability audits.
- **Graduated sections move to authoritative specs** `FR-living-spec-roadmap-graduation`: When a roadmap section is ready for implementation, its content is moved (not copied) into the authoritative spec for that lane, and the roadmap section is removed. The roadmap remains the staging ground; the lane specs remain the source of truth for what is current.
- **Roadmap slugs use a reserved prefix** `FR-living-spec-roadmap-slug-prefix`: Requirements in roadmap supplements use a reserved slug prefix (e.g., `FRR-` for "future requirement roadmap", `ACR-` for "future acceptance criterion roadmap") so they are visually distinct from authoritative slugs and tooling can skip them in coverage/traceability checks.
- **Multi-phase feature planning** `FR-living-spec-multi-phase-roadmap`: A roadmap file can organize forward-looking content by phase or iteration (e.g., "V2", "Fast Follow", "Phase 2") so multi-phase work can be scoped and spec'd up front without pretending that future phases are current state.

### Temporal Language Audit

A new audit detects temporal and phasing language in authoritative specs and flags it for removal.

- **Temporal language patterns flagged** `FR-living-spec-temporal-audit-patterns`: The audit scans authoritative specs (product, design, engineering, QA — not roadmap) for temporal language patterns including:
  - **Phasing/versioning**: "MVP", "phase [N]", "iteration [N]", "first version", "V[N]", "initial release"
  - **Future-tense**: "will be added", "to be implemented", "planned for", "will support", "will include", "will provide", "will allow", "will enable"
  - **Phasing vocabulary**: "eventually", "upcoming", "next [release|version|phase|iteration]", "not yet"
  - **Setup/framing language**: "establishing", "groundwork", "sets the stage", "serves as the basis", "lays the groundwork", "paves the way"
  - **Work-in-progress markers**: "under development", "TODO", "FIXME"
  Patterns exclude bare words like "future", "later", "next", or "established" (past tense) that are too common in legitimate meta-description.

  Projects configure which patterns apply via `pdeq.json`:
  - `temporalAudit.patterns` (array): Fully replaces the default pattern list. Use when you want complete control.
  - `temporalAudit.exclude` (array): Removes specific patterns from the defaults. Useful when a domain term (e.g., a product named "MVP", a methodology using "iteration") collides with a default pattern. Each entry is an exact string match against the default pattern list.
  - `temporalAudit.include` (array): Adds project-specific patterns on top of the defaults. Each entry is a regex string matching the same format as the defaults.
  - Resolution order: defaults → `exclude` (if `patterns` is not set) → `include`. If `patterns` is set (non-empty), it replaces all defaults and `exclude`/`include` are ignored.

  Each match is reported with file, line, and flagged text.
- **Audit runs in multiple modes** `FR-living-spec-temporal-audit-modes`: The audit can run on-demand (via a dedicated command), as part of the kickoff quality-check step, in CI, and at commit time. The commit-time mode blocks commits by default when temporal language is detected. Projects can opt out via `temporalAudit.blockCommit: false` in `pdeq.json` for incremental cleanup, but the default enforces pristine specs.
- **Suggested rewordings** `FR-living-spec-temporal-audit-rewording`: For each flagged instance, the audit suggests how to reword it: either move the content to roadmap (if it describes future work), or rewrite it in present tense describing current state (if the work has shipped and the language is stale).
- **Exempt roadmap and decisions log** `FR-living-spec-temporal-audit-exemptions`: The audit does not scan `roadmap/` (temporal language is expected there) or `decisions.md` / `decisions-pending.md` (historical context legitimately references past phases).

### Spec Authoring Guardrails

The kickoff workflow and spec templates actively guide authors away from temporal language.

- **Kickoff warns on temporal language** `FR-living-spec-kickoff-temporal-check`: During kickoff (Step 4, quality checks), the temporal language audit runs over newly created or updated specs, and any findings are reported before the kickoff completes. This catches phasing language at authoring time.
- **Spec template guidance** `FR-living-spec-template-guidance`: The product spec template in `product/AGENTS.md` includes a brief note in the guidelines section reminding authors that specs describe current state and that forward-looking ideas belong in roadmap, not in the spec itself.
- **Present-tense prose, including Open Questions** `FR-living-spec-present-tense-prose`: All authoritative spec prose is written in present tense describing current or planned-as-current state. Open Questions sections are a common violation site: hedged phrasings like "a future question", "for now", "a later addition", or "a future decision" are temporal language and are flagged like any other phasing language. An out-of-scope item is stated as "is out of scope here"; an assumption, as "is the current assumption".
- **Spec-only changes are not audit-exempt** `FR-living-spec-spec-only-blocking`: A change that touches only spec markdown is subject to the same blocking audits as a code change — the temporal audit gates spec prose, not just code. A kickoff that only writes specs runs the temporal audit in its blocking (commit-time) mode before the work is pushed, not only in advisory mode locally.

## Non-Functional Requirements

- **Deterministic audit** `NFR-living-spec-deterministic-audit`: The temporal language audit is a deterministic keyword/pattern scan (like the lane-discipline lexical backstop), not an LLM-based review, so it is fast, reproducible, and suitable for commit-time and CI use.
- **No false-positive flood** `NFR-living-spec-low-noise`: The audit's pattern list is curated to minimize false positives. Legitimate uses of flagged words (e.g., "version" in a glossary entry defining a term, "iteration" describing an algorithm's loop) should not trigger warnings. Patterns are anchored or contextualized to catch phasing language specifically.
- **Roadmap remains lightweight by default** `NFR-living-spec-roadmap-lightweight-default`: The expanded roadmap structure (spec supplements with slugs) is opt-in. Roadmap files can still be simple bullet lists as they are today; the structured-spec mode is used only when multi-phase planning or detailed future scoping is needed.

## Acceptance Criteria

These are the testable conditions that define "done."

- [ ] **Roadmap can hold spec-shaped sections** `AC-living-spec-roadmap-spec-sections`: A roadmap file can contain a section with requirements using `FRR-`, `NFRR-`, `ACR-` slugs, and those requirements are recognized as forward-looking (not authoritative) by tooling.
- [ ] **Roadmap slugs exempt from traceability** `AC-living-spec-roadmap-slugs-exempt`: Requirements with roadmap slug prefixes (`FRR-`, `NFRR-`, `ACR-`) do not appear in `index.md` and do not trigger traceability warnings or blocks.
- [ ] **Graduated roadmap content moves to authoritative specs** `AC-living-spec-graduation-moves-content`: When a roadmap section is implemented, its requirements are renumbered with authoritative slugs (`FR-`, `NFR-`, `AC-`) and moved into the product/design/engineering spec, and the roadmap section is deleted.
- [ ] **Temporal audit detects common patterns** `AC-living-spec-temporal-patterns-detected`: The audit flags at least the following in authoritative specs: "MVP", "phase 1", "iteration 2", "V2", "initial release", "will be added", "to be implemented", "will support", "not yet", "establishing", "groundwork", "under development", "TODO".
- [ ] **Exclude removes patterns from defaults** `AC-living-spec-exclude-removes-patterns`: Setting `temporalAudit.exclude: ["\\bMVP\\b"]` in `pdeq.json` prevents "MVP" from being flagged without affecting other default patterns.
- [ ] **Include adds patterns on top of defaults** `AC-living-spec-include-adds-patterns`: Setting `temporalAudit.include: ["\\bmy-term\\b"]` in `pdeq.json` adds "my-term" to the list of flagged patterns alongside all defaults.
- [ ] **Patterns replaces everything** `AC-living-spec-patterns-full-replacement`: Setting `temporalAudit.patterns: ["\\bmy-only-term\\b"]` in `pdeq.json` causes the audit to only flag "my-only-term" and ignore all defaults, exclude, and include.
- [ ] **Temporal audit suggests fixes** `AC-living-spec-temporal-suggestions`: For each flagged instance, the audit output includes either a suggested rewording or a note to move the content to roadmap.
- [ ] **Temporal audit runs in kickoff** `AC-living-spec-temporal-in-kickoff`: The kickoff workflow (Step 4) runs the temporal audit over created/updated specs and reports findings before completion.
- [ ] **Temporal audit does not scan roadmap** `AC-living-spec-roadmap-not-scanned`: Running the temporal audit does not flag content in `roadmap/` files.
- [ ] **Spec template includes guidance** `AC-living-spec-template-has-guidance`: The product spec template in `product/AGENTS.md` includes a reminder about living-document discipline and directing future plans to roadmap.
- [ ] **Hedged open-question phrasing is flagged** `AC-living-spec-open-questions-present-tense`: An Open Questions entry phrased as "a future question" or "for now" is flagged by the temporal audit and reworded in present tense.
- [ ] **A spec-only kickoff runs the blocking audit** `AC-living-spec-spec-only-blocking-ran`: A kickoff that produced only spec markdown reports a blocking-mode temporal audit result (pass or findings) in its summary.

## Open Questions

- None currently. The roadmap slug prefix choice (`FRR-` / `NFRR-` / `ACR-`) and the blocking-by-default enforcement are settled decisions recorded in the decision log.

## Dependencies

- The kickoff workflow invokes the temporal audit as part of Step 4 quality checks.
- The traceability audit (`scripts/audit-traceability.sh`) is extended to recognize and skip roadmap slug prefixes.
- The lane-discipline feature provides a model for a deterministic lexical audit (keyword scan, warn-only mode, per-project config toggle); this feature follows the same pattern for temporal language.
