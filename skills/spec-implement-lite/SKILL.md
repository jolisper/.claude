---
name: spec-implement-lite
description: >
  Implements a full technical-spec.md spec end-to-end with test-driven development:
  plans ordered phases, sets up scaffolding, and drives logic phases with
  red-green-refactor until every behavior and invariant has a passing test.
  Prompt-only (lite) version of spec-implement: no scripts, no hooks.
disable-model-invocation: true
argument-hint: "<initiative-name> | <path to technical-spec.md> [--auto]"
allowed-tools: Read Glob Grep Write Edit Bash Agent
effort: high
---

# spec-implement-lite

Implement the spec named by `$ARGUMENTS` end-to-end, test first.

## 1. Read the spec
- If `$ARGUMENTS` contains `--auto`, remove it from the name and remember auto mode (Step 7).
  In auto mode, never print a menu or wait for a reply: in Step 2 proceed (a), in Step 3
  start from the first pending phase (a), or resume after the last completed phase (a).
  Where the spec leaves a choice open, pick the conventional default and append it to
  `initiatives/<name>/decisions.md` under `## spec-implement-lite`, one line each:
  `- <question> → <choice> (default)`. Create the file or the heading if missing.
- An initiative name means `initiatives/<name>/technical-spec.md` and, if present,
  `initiatives/<name>/functional-spec.md`. A path means that technical spec; look for
  `functional-spec.md` next to it. If the technical spec is missing, say so and stop.
- Read both. The functional spec's numbered invariants are the acceptance criteria.

## 2. Scan the project
- Find what already exists and the test runner for each layer (from its manifest or
  config, e.g. `pytest tests/`). Note any layer with no test harness.
- Run `git status --short`. If the tree has uncommitted changes, print
  `(a) Proceed (b) Cancel` and wait for a reply; on (b) stop.

## 3. Plan the phases
Follow the spec's **Implementation sequence** (else derive the order from **Proposed
changes**). Classify each phase by its output:
- **[Scaffold]**: config, build, schema, layout, wiring with no logic.
- **[TDD]**: functions, handlers, components with testable behavior.
- Split mixed phases into Scaffold then TDD; add a test-harness Scaffold phase before the
  first TDD phase of a layer without one; mark phases whose outputs exist **[Done - skip]**.

Print the numbered plan, then `(a) Start from the first pending phase (b) Start from a
specific phase (c) Cancel` and wait for a reply.

If `initiatives/<name>/logbook.md` already records completed phases, offer instead:
`(a) Resume after the last completed phase (b) Start from a specific phase (c) Start over
(d) Cancel`.

## 4. Keep a short logbook
Write `initiatives/<name>/logbook.md` yourself: the plan, then one line per completed
phase (`phase <N> done: <summary>`), and a closing summary. Keep it short; it exists so a
later session can resume.

Read `~/.claude/tdd/lessons/LESSONS.md` and its linked lessons if they exist, and apply
them in every TDD phase.

## 5. Execute the phases
Run every phase to completion without pausing to ask "shall I continue?".

**Scaffold phase**: write exactly what the spec defines for it, no logic, then verify the
project builds or installs and the test runner starts. If it cannot, stop and report.

**TDD phase**: repeat red-green-refactor, one behavior at a time:
1. **Red**: pick the next untested behavior of this phase from the spec. Write one test
   for it, run it, and confirm it fails for the right reason.
2. **Green**: write the minimum implementation that makes it pass; run the whole suite.
3. **Refactor**: clean up without changing behavior; the suite stays green.

The phase is done only when every function, endpoint, error path and invariant it covers
has a passing test. Check the list against the spec before moving on.

You may do the cycles yourself or delegate steps to the `tdd-red`, `tdd-green` and
`tdd-refactor` agents (or a general agent for scaffolding) when that keeps your context
small or the work isolated. Your choice; give any agent the spec section, the behavior,
the files involved and the exact test command.

Shell rules (other forms are denied): one plain command per Bash call, no `$VAR`,
subshells, redirects, heredocs or `cat >>`; write files with Write or Edit.

## 6. Close
Stop any service you started. Run the full suite once more. Print:

```
Implementation complete.
Phases executed: <S> scaffolding, <T> TDD
Tests: <count> passing
Files created or modified: <count>
```

Then add the closing summary to the logbook, set its status to complete, and end it with
a `## Implementation files` section listing every file written or modified, one full
path per line (no brace or wildcard shorthand). `spec-verify-static` and
`spec-verify-dynamic` read this section.

## 7. Auto verification (only with `--auto`)
After Step 6, verify and correct without asking, for at most 2 rounds:

1. **Static**: read `~/.claude/skills/spec-verify-static/SKILL.md` and follow it for this
   initiative. For each uncovered invariant, write a test for it; if the test fails, fix
   the implementation (minimum change) and run the whole suite.
2. **Dynamic**: if a `.claude/skills/run-*/SKILL.md` recipe exists, read
   `~/.claude/skills/spec-verify-dynamic/SKILL.md` and follow it with that recipe. Skip its
   yes/no confirmation when every dependency is local; if any dependency is production or
   unknown, do not exercise anything and report it. No recipe: skip dynamic and say so.
   Exercise every invariant that has a runtime surface against the live app, one by one,
   as that skill describes; "covered by tests" is not a reason to skip one. For each
   invariant not exercised, give the skill's skip reason.
   A denied command never ends this step: try a plain form of it, or note the invariant as
   not exercised and continue.
3. **Triage** each failure as `defect`, `flaky` (re-run once), `environment` or
   `spec-mismatch`. Fix only defects, test first: a test that reproduces the observed
   failure, confirmed red, then the minimum fix, then the whole suite green. Never edit the
   specs; report spec mismatches. Touch only files the finding implicates.
4. Start another round only if this round fixed something; stop after round 2.

Append `## Auto verification` to the logbook: per round, the findings with their triage,
the fixes with the tests that cover them, anything not exercised, and the stop reason.
Print a summary: invariants covered (static), passed/failed (dynamic), fixes, open items.

## Stop and ask when
- the spec has no usable implementation order;
- a phase's prerequisites from earlier phases are missing;
- a phase would write a file a later phase owns;
- scaffolding contradicts a spec constraint.
- in auto mode, a fix would require changing the spec.

In auto mode, "ask" means stop and report the reason; nobody will reply.
