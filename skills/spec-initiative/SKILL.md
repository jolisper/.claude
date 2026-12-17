---
name: spec-initiative
description: >
  Create initiatives/<name>/initiative.md — the intent-level anchor for a spec-workflow
  initiative. Use when starting a new initiative, before running spec-functional.
  Accepts a free-form description and produces a structured document covering Problem,
  Goals, Non-goals, and Scope.
disable-model-invocation: true
argument-hint: "<description> [--auto]"
allowed-tools: Read Write Agent Bash(git rev-parse:*) Bash(git fetch:*) Bash(git checkout:*)
when_to_use: >
  Invoke when the user wants to start a new initiative, capture the "why" behind upcoming
  work, or create the upstream document that feeds into spec-functional. Run this skill
  first — initiative.md is the input to spec-functional.
effort: high
---

Create `initiatives/<name>/initiative.md` — the first step in the spec-workflow distillation
pipeline. This document operates at the intent level: it captures why the work exists and what
outcome is wanted, before any behavioral or technical decisions are made.

**All prompts use plain text menus — never call AskUserQuestion.**

## Auto mode (`--auto`)

If `$ARGUMENTS` contains `--auto`, remove it from the description and run the whole
pipeline without asking anything: this skill, then spec-functional, spec-technical and
spec-implement-lite (Step 8). In auto mode, never print a menu or a question and never wait
for a reply; each menu below has its auto answer here:

- Step 3: use the suggested name. Step 4: if `origin/main` is unavailable, branch from the
  current HEAD; if the branch exists, check it out (a). Step 6: overwrite (a).
- Step 5 and Open questions: do not ask; resolve every gap with the decision rule.

**Decision rule** (shared by every skill in the pipeline): resolve each question with the
first source that settles it: (1) the input and its Given requirements; (2) earlier specs,
research or existing code; (3) the conventional default, the simplest behavior that is
standard for the stack and contradicts neither (1) nor (2), preferring explicit rejection
of bad input over silent acceptance. Never leave a question open. Log every choice settled
by (2) or (3) in `initiatives/<name>/decisions.md` as one line under the step's heading:
`- <question> → <choice> (<prior|default>)`. Log only what a reviewer might want to
change; choices settled by (1) are not logged.

## Steps

**Step 1 — Accept the description**

`$ARGUMENTS` is the initiative description. Accept any form: a sentence, a paragraph,
bullet points, pasted notes.

If `$ARGUMENTS` is empty, ask:

```
What is this initiative about? Give me a short description.
```

If `$ARGUMENTS` contains a file path, read it and treat its content as the description.
If `$ARGUMENTS` contains a URL, fetch it and treat the content as the description.

**Step 2 — Resolve the project root**

Run `git rev-parse --show-toplevel` to find the project root. All file paths are relative
to it. If the command fails, use the current working directory and note it.

**Step 3 — Derive the initiative name**

Suggest a kebab-case `<name>` derived from the description. Present the suggestion:

```
Initiative directory: initiatives/<name>/
Use this name, or enter a different one (kebab-case):
```

Use whatever the user confirms as `<name>`.

**Step 4 — Create the initiative branch**

Run `git fetch origin` to update the remote-tracking ref, then create and switch to a new
branch named `<name>` from `origin/main`:

```
git fetch origin
git checkout -b <name> --no-track origin/main
```

`--no-track` is required: without it, `checkout -b <name> origin/main` sets the new
branch's upstream to `origin/main`, so a later plain `git push` would push straight onto
the remote's `main` instead of creating `<name>` on the remote.

If `git checkout -b <name> --no-track origin/main` fails because the branch already exists, ask:

```
Branch <name> already exists. How do you want to proceed?
(a) Check it out as-is
(b) Cancel
```

On (b): stop.

**Step 5 — Gather remaining context**

Identify what's still needed to draft a complete `initiative.md`. Ask only for what cannot
be inferred from the description — in a single plain text message covering all gaps:

- **Scope boundaries** — what components or areas are in or out of scope?
- **Non-goals** — explicit exclusions the user has in mind?
- **Open questions** — known unknowns or blockers to capture?

If the description is detailed enough to draft all sections without ambiguity, skip this step.

Never ask more than one round.

**Step 6 — Check for an existing initiative**

Read `<project-root>/initiatives/<name>/initiative.md` to check whether the file exists. If the read succeeds, ask:

```
initiatives/<name>/initiative.md already exists. How do you want to proceed?
(a) Overwrite with a new initiative doc
(b) Cancel
```

On (b): stop.

**Step 7 — Draft and write**

Draft the document in one pass — do not ask questions during this step.

Write to `<project-root>/initiatives/<name>/initiative.md`, creating the directory if needed.

If the Write fails: report the error and print the full drafted content to the conversation
so nothing is lost.

Also write `<project-root>/initiatives/<name>/logbook.md` with this content, using today's
date for `started`:

```
---
status: in-progress
started: <YYYY-MM-DD>
---
```

In auto mode, also write `<project-root>/initiatives/<name>/decisions.md`:

```
# Automatic decisions: <name>

Choices the pipeline made without asking. To change one, cite its line and ask.

## spec-initiative
<one line per decision, or "- none">
```

After the writes succeed, output (manual mode; in auto mode go to Step 8):

```
initiatives/<name>/initiative.md written.
initiatives/<name>/logbook.md created.
Next: /spec-functional initiatives/<name>/initiative.md
      (or /spec-research-start first, if the open questions are too large for the codebase alone)
```

**Step 8 — Run the rest of the pipeline (auto mode only)**

Run these in order, each in its own general-purpose subagent so it starts with a fresh
context. Give each this prompt: "Read `~/.claude/skills/<skill>/SKILL.md` and follow it with
arguments `<arguments>`. Project root: `<project-root>`. Auto mode: nobody will answer;
never ask or wait."

1. `spec-functional` with `initiatives/<name>/initiative.md --auto` → `functional-spec.md`
2. `spec-technical` with `<name> --auto` → `technical-spec.md`
3. `spec-implement-lite` with `<name> --auto` → implementation, logbook marked complete

After each step, check that its output exists. If it does not, or the subagent reports that
it stopped, stop the pipeline and report which step failed and why. When all steps finish,
print the implementation summary and the path to `decisions.md`.

## initiative.md structure

Write these sections in order. All content is free prose or structured lists — no numbered
invariants anywhere in the document.

**Problem** — The situation or gap that motivates this initiative. Answers "why now" and
"what is missing or broken." One to three paragraphs. No solution language.

**Goals** — What the initiative must achieve. Each goal is a declarative statement of
intent, not an implementation step.

**Non-goals** — Explicit scope exclusions. Omitting something from Goals is not sufficient;
contested or easily-assumed scope must be named here.

**Scope** — Free prose estimating affected components, subsystems, or effort. Need not be
precise — its purpose is to surface hidden dependencies and size the work roughly.

**Given requirements** — Concrete behaviors, names, formats and values the user stated in
the input, copied as written. Do not summarize, merge or reinterpret them; spec-functional
must honor them. Omit this section if the input states none.

**Open questions** — Unresolved decisions or external dependencies. Each entry names the
question and, if known, who owns the answer. Omit this section entirely if no open
questions exist. In auto mode, omit it: every question is resolved and logged instead.

## Writing guidance

Stay at the intent level. This document answers "why this work" and "what outcome is
wanted" — not "what the system does" or "how it is built." Appropriate vagueness is a
feature: resolving behavioral or technical questions here short-circuits the stages designed
to do that work and removes the human judgment gates between them. The intent-level rule
applies to what you add, not to requirements given in the input.

Do not include implementation decisions, technology choices, or numbered behavioral
invariants — those belong in later stages.
