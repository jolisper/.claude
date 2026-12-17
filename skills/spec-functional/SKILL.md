---
name: spec-functional
description: >
  Write a functional-spec.md behavioral spec for a feature from the consumer's perspective.
  Use when the user asks for a functional spec, PRD, behavior doc, or wants
  to define what a feature should do before implementation. Always run before spec-technical —
  functional-spec.md is the required input for the technical plan.
disable-model-invocation: true
argument-hint: "<definition> [--auto]"
allowed-tools: Read Glob Grep AskUserQuestion Write Bash(git rev-parse:*)
when_to_use: >
  Invoke when the user asks for a functional spec, PRD, behavioral contract, functional-spec.md,
  or wants to define feature behavior before writing code. Also invoke when the user
  has a feature description that needs to be formalized as a numbered, testable spec.
  Run this skill first — spec-technical requires functional-spec.md to exist.
effort: high
---

Write a `functional-spec.md` behavioral spec for a feature. The functional spec defines what the
consumer observes, what invariants hold, and what edge cases must be handled — with no
implementation details. It is the source of truth for what the feature does.

## Auto mode (`--auto`)

If `$ARGUMENTS` contains `--auto`, remove it and run without asking anything: never print a
menu or a question, never call `AskUserQuestion`, never wait for a reply. Auto answers:
Step 3 use the inherited or suggested name; Step 4 continue without an unreadable file (a);
Step 5 resolve every gap with the decision rule instead of asking; Step 6 no mockup (b);
Step 7 overwrite (a). In Step 8, never write an open question: resolve it with the rule.

Decision rule: as defined in `~/.claude/skills/spec-initiative/SKILL.md` (Auto mode): first
the input and Given requirements, then earlier specs, research or code, then the
conventional default. Append each choice settled by the second or third source to
`initiatives/<name>/decisions.md` under `## spec-functional`, one line each:
`- <question> → <choice> (<prior|default>)`. Create the file or the heading if missing.

## Steps

**Step 1 — Accept the definition**

`$ARGUMENTS` is the definition — the user's starting description of the feature. Accept
any form: a sentence, a paragraph, bullet points, links to documents, pasted requirements.
If `$ARGUMENTS` is empty, ask:

```
What feature or behavior should this spec define?
```

If the definition contains file paths or URLs to reference material, read them before
proceeding.

**Step 2 — Resolve the project root**

Run `git rev-parse --show-toplevel` to find the project root. All file paths in this
skill are relative to it. If the command fails (not a git repo), use the current working
directory as the project root and note it in the output.

**Step 3 — Derive the spec identifier**

If `$ARGUMENTS` is (or contains) a path to an `initiatives/<name>/initiative.md` file —
as produced by `spec-initiative`'s `Next:` pointer — **inherit `<name>` from that file's
parent directory** instead of deriving it from the definition text. This keeps every stage
under the same `initiatives/<name>/` directory. Present it as the default:

```
Initiative directory: initiatives/<name>/ (from initiative.md)
Use this name, or enter a different one (kebab-case):
```

Otherwise, suggest a kebab-case `<name>` derived from the definition (e.g. "inline table
rendering in block output" → `inline-table-rendering`) and present the suggestion:

```
Initiative directory: initiatives/inline-table-rendering/
Use this name, or enter a different one (kebab-case):
```

Use whatever the user confirms as `<name>`.

**Step 4 — Auto-read initiative context**

Attempt to read `<project-root>/initiatives/<name>/initiative.md`.

- If found: print `Found initiatives/<name>/initiative.md — using it as context.` then
  incorporate its content into the definition before proceeding. If `$ARGUMENTS` was
  empty, the initiative file alone serves as the definition — do not ask for one.
- If not found: proceed silently, no message.
- If the read fails (file exists but cannot be read): report the error and ask:
  ```
  Could not read initiatives/<name>/initiative.md. How do you want to proceed?
  (a) Continue without it
  (b) Cancel
  ```

Research lives under `initiatives/<src>/`, where `<src>` is `<name>`, or `<parent>` if
`<name>` is a partition part (its `initiative.md` ends with `Part of [<parent>](…)`). If
`<src>/logbook.md` has `research: open` in its frontmatter, stop:

```
Research is still open for <src>. Run /spec-research-end first
(or set `research: closed` in initiatives/<src>/logbook.md to override).
```

Otherwise, if `initiatives/<src>/research/` exists, read every `*.md` in it; if not,
proceed silently. Use it as feasibility input: it shows what is
achievable and how, which can shape the behaviors worth specifying. Findings tagged `tested`
are reliable; treat `documented` and `inferred` ones as unverified. Keep implementation
detail — algorithms, snippets, library choices — out of the spec: invariants describe only
what the consumer experiences.

**Step 5 — Gather remaining context**

Using the definition as a starting point, identify what is still needed before drafting.
Ask only for what cannot be inferred from the definition — in a single `AskUserQuestion`
call covering all gaps:

- **Consumer type** — who interacts with this surface (end user, API caller, CLI user,
  data model consumer). Infer from the definition when possible; ask only if ambiguous.
- **Key behaviors** — what the feature must do. Extract from the definition first; ask
  only to fill genuine gaps.
- **Known edge cases** — ask if the definition is sparse; users often have specific
  failure modes in mind.

Do not ask for information already present in the definition. One question covering all
gaps is better than several sequential questions.

Each question in the `AskUserQuestion` call must have at least 2 distinct options.
Do not include preamble or summary entries — every entry must be a real question.

**Step 6 — Ask about design mockups (UI features only)**

If the feature has visual interaction or UI states, ask:

```
Does a design mockup exist for this feature?
(a) Yes — provide a link or file path
(b) No
```

- On (a): include the link or path in the spec under `## Design`.
- On (b): note `Design: none provided` in the spec.
- If the feature is purely non-visual (data model, API, CLI without interactive output):
  skip this step entirely.

**Step 7 — Check for an existing spec**

Read `<project-root>/initiatives/<name>/functional-spec.md` to check whether the file exists. If the read succeeds, ask:

```
initiatives/<name>/functional-spec.md already exists. How do you want to proceed?
(a) Overwrite with a new spec
(b) Cancel
```

On (b): stop.

**Step 8 — Draft and write functional-spec.md**

Draft the full spec — do not ask questions during this step. Everything needed was
gathered in Steps 1–6. Write in one pass.

Every item under **Given requirements** in initiative.md must be covered by at least one
invariant, or listed as an explicit open question if the spec departs from it. Before
writing, check each given requirement against your draft; never drop one silently.

Write to `<project-root>/initiatives/<name>/functional-spec.md`. Create the directory if it does not
exist.

If the Write fails: report the error and print the full drafted content to the
conversation so nothing is lost.

After the write succeeds, output:

```
initiatives/<name>/functional-spec.md written.
Next: /spec-technical <name>
```

## functional-spec.md structure

**Required sections:**

1. **Summary** — 1–3 sentences: feature name, desired outcome, consumer type.
2. **Behavior** — Numbered list of testable invariants. See "The Behavior section."

**Optional sections** — include only when they add signal; omit the heading if empty:

- **Problem** — Only when the motivation is not obvious from Summary.
- **Goals / Non-goals** — Only when scope is ambiguous or contested.
- **Design** — Link or path to mockup, or `Design: none provided` for visual features
  without one. Omit for non-visual features.
- **Open questions** — Prefer `**Open question:** …` inline next to the relevant
  invariant. Use a dedicated section only when multiple unresolved questions need
  collecting.

Do not include Validation, Testing, or Success criteria sections — those belong in
`technical-spec.md`.

## The Behavior section

Behavior is the spec. Everything else is framing.

Write Behavior as a numbered list of invariants, not prose. Each invariant must be
independently testable and describe observable behavior from the consumer's perspective.
Together they must be complete: a reader who finishes Behavior has no remaining questions
about what the feature does in any situation.

Cover at minimum:

- **Happy path** — default behavior and the canonical flow.
- **States and transitions** — every state the consumer can observe, and transitions
  between them.
- **Inputs and responses** — all inputs the consumer can provide and what happens for
  each.
- **Empty, error, loading, cancellation** — behavior in each terminal or waiting state.
- **Edge cases** — permission denied, offline, timeouts, races between state changes,
  concurrent instances, stale or missing data, interactions with adjacent features.
- **Invariants that must not regress** — behaviors explicitly non-negotiable.

Length follows the feature. A trivial feature may need a handful of invariants; a
complex one may need many, organized into sub-sections per state or flow. Err toward
one more edge case rather than one fewer.

## Writing guidance

- Concrete, observable behavior over aspirational wording.
- Each invariant describes what the consumer experiences, not what the code does.
- Avoid implementation details unless directly visible to the consumer.
- Each section earns its place; omit rather than pad.
- Interaction convention: `AskUserQuestion` is reserved for the single multi-gap
  context-gathering step (Step 5). Every binary confirm/overwrite/cancel gate uses a
  plain-text (a)/(b) menu — never `AskUserQuestion`. `spec-technical` follows the same rule.
- When updating an existing `functional-spec.md`: append new invariants at the end — never
  insert mid-list or renumber. `technical-spec.md` references invariants by number;
  renumbering silently breaks those references.

## Length heuristic

Keep framing sections thin; let Behavior carry the length.

- Trivial tweak: no spec needed.
- Small feature (one module, few edge cases): ~30–60 total lines.
- Medium feature (cross-module, multiple states): ~80–150 total lines.
- Large feature: longer is fine; most of the length lives in Behavior.

If the same idea appears in both Summary and Behavior, keep it in Behavior and shorten
or omit the framing.
