# Build Files

Phase 6 emits five files. They are not documentation, they are the working memory the build reads and updates. This file gives the exact template and the update rule for each, plus the one principle that makes the discipline actually fire.

## The authority principle (read first)

Any rule you want the build agent to execute lives in `CLAUDE.md` and nowhere else as an instruction. In a Claude Code build session the agent reliably reads and acts on `CLAUDE.md`, and it treats every other file as data it edits. So a rule written as prose inside `PROGRESS.md` or `PLAN.md` is a reminder for the human, not something the agent will run. Put the enforceable copy of a rule in `CLAUDE.md`; if you want a human-facing echo elsewhere, keep it to one line and do not pretend both copies are authoritative.

Fill every file with content specific to this project. A template left full of generic placeholders is the generic plan this skill exists to avoid.

## PLAN.md

The frozen scope contract. Audience: the human, with the agent reading it for scope. Update rule: PLAN changes only on a deliberate scope decision, and any change gets a dated line in PROGRESS so scope drift is visible rather than silent.

```
# [Project] Plan

## Verdict
[Strong, with the one-line reason from vetting.]

## Signal
[The distinct signal this proves, and how it differs from existing projects.]

## MVP scope
[The smallest version that shows the signal.]

## Not building
- [Tempting feature], later
- [Tempting feature], never

## Modules (slice-first order)
[Each module spec, in build order. Use the template from scope-and-modules.md.]

## Resume bullets
[The bullets from Phase 5, with metric placeholders. These are canonical; README mirrors them.]
```

## CONTEXT.md

The facts, decisions, and risks the build should not have to rediscover. Audience: the build agent's starting context, and the human's interview prep later. Update rule: append a decision record whenever a non-obvious choice gets made (what was decided, why, and the alternative rejected). This is what stops the agent re-litigating settled decisions, and it is the raw material for interview answers.

```
# [Project] Context

## Problem
[One paragraph: what this solves and for whom.]

## Data and schema
[Data shape, schema, or sources. "None yet" if not applicable.]

## Key decisions
- Decision: [what] | Why: [reason] | Rejected: [the alternative, and why not]

## Risks and unknowns
- [Known risk or open question, and how you plan to handle it.]
```

## PROGRESS.md

The build log. Audience: human-facing record. The agent writes entries because `CLAUDE.md` tells it to; the line here is a reminder, not the enforcing rule. Update rule (human reminder): after each passing acceptance test, append one entry and commit.

```
# [Project] Progress

> Reminder: after each passing acceptance test, append an entry below and commit. The enforcing rule lives in CLAUDE.md.

## Log
- [YYYY-MM-DD] | slice [n], module [name] | passed: [which acceptance test] | commit: [hash] | next: [what is next]
```

Leave the log empty apart from the one example line showing the format.

## CLAUDE.md

The build agent's contract. Audience: the agent (authoritative). This is where every executable rule lives. Update rule: change it when a convention changes; it is the one file the agent treats as instructions.

```
# [Project]

[One-line description.] Stack: [languages, frameworks, versions].

## Conventions
- Language and version: [e.g. Python 3.10]
- Structure: [where code, tests, and data live]
- Test command: [how to run the acceptance tests]

## Rules for the build agent
- Build slice-first in the module order set in PLAN.md. Do not jump ahead to a later slice.
- After every passing acceptance test, append an entry to PROGRESS.md (format in that file), then stop for the human to commit. Never auto-commit under any circumstances.
- Treat git output as the ground truth over your own narration. If git and your summary disagree, git is right.
- Do not change scope in PLAN.md without flagging it first; a scope change gets a dated line in PROGRESS.
- When blocked, reduce to the smallest reproduction before proposing a fix.

## Where to look
- PLAN.md for scope and module order.
- CONTEXT.md for decisions already made and why.
```

## README.md

The public, hire-me face of the repo. Audience: a recruiter or engineer skimming the repo. Update rule: fill the metric placeholders once measured, and keep the headline claim in sync with the canonical resume bullets in PLAN.md.

```
# [Project]

[One-line pitch: the signal in plain terms.]

## What it does
[The impact framing, mirroring the resume bullets.]

## Demo
[Screenshot or short clip placeholder.]

## Stack
[The stack, with one line on why.]

## How it works
[The architecture in a few lines, and the one interesting decision worth reading CONTEXT.md for.]

## Results
[Metric placeholders to fill once built: [N], [X percent], [Y ms].]

## Run it locally
[The steps to clone, install, and run.]
```

## On the two copies of the resume bullets

The bullets live canonically in PLAN.md and are mirrored, in public-facing language, in README.md's "What it does" section. When a bullet is finalized or a metric filled, update both. PLAN is the source of truth; README is the shop window.
