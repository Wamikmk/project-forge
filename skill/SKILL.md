---
name: project-forge
description: Turn a raw project idea into a vetted, scoped, resume-ready build plan that ships with its own working-memory files and update discipline. PRIMARY TRIGGER is the slash command "/forge [idea]": when the user types this, ALWAYS trigger this skill. Also trigger on "/scope [idea]" (alias) and on explicit phrases like "turn this idea into a build plan", "scope this project for my portfolio", "plan a project I can put on my resume", or "is this idea worth building". This is the build-planning leg of the user's set, alongside /aha (visual insight) and /drill (retention). Do NOT trigger on requests to actually write the project's code, debug it, or build artifacts: forge plans, it does not implement. Do NOT trigger on aimless "what should I build" with no candidate idea on the table.
---

# Project Forge

Turn a raw project idea into a build plan that is already framed for a resume and already carries the discipline to finish. The output is a set of files written to `/mnt/user-data/outputs/`, shared via `present_files`, that the user drops into a fresh repo and builds from in Claude Code.

Forge plans. It does not write the project's code. The build happens later in Claude Code using the files forge emits and the user's existing `/start`, `/end`, `/review` rituals. If you find yourself writing the project's implementation, stop. That is not this skill.

This is the build-planning leg of the user's set, alongside `/aha` (visual insight) and `/drill` (retention).

## The non-negotiable shape

Vet before you plan, and be willing to kill. The whole value of this skill is that it refuses to dress a dead idea up as a pretty plan. A weak idea that gets a polished six-phase plan has failed the user worse than an honest "this one is too thin, build X instead." The user has killed a project before on an honest call and wants that same judgment here.

The plan you emit must be specific to THIS idea. If the module breakdown, the risks, and the resume bullets would read the same for any project, you have not used the inputs. A generic plan is a failed plan.

The emitted files are not documentation. They are working memory that the build will read and update. Every file ships with the rule for how it gets updated, so the discipline is wired in from day one, not bolted on when the user is tired at session four.

## Six phases, in order

This runs interactive, but interactive does not mean a question at every step. Stop only where the plan genuinely forks. Everywhere else, propose with your reasoning and let the user redirect. Treat it like an architect conversation, not a form.

### Phase 1: Intake [stop]

Read the idea and everything you already know about the user (their stack, their existing projects, the roles they target). Then ask ONLY the few things you cannot infer about this specific idea. One short burst, not a form. Do not ask what the prompt or your existing knowledge already answers.

Match the tool to the question. Use `ask_user_input_v0` for choice-shaped questions where you can list the options (target role, deployment target, scope ambition). Ask open questions that need free text (the data source, the hard constraint, what they want to learn from the build) as plain prose. Do not force an open question through the picker, and do not invent multiple-choice options just to use the tool.

If the user named a target role in the invocation, capture it. The resume bullets in Phase 5 aim at it. If they did not, ask once here.

### Phase 2: Vet honestly [conditional stop]

Score the idea against what a real portfolio piece needs. Read `references/vetting.md` for the rubric, the thresholds, and the signal-gap check. Return one of three verdicts:

- **Strong**: note why in a line or two, then continue.
- **Weak but fixable**: stop. Say exactly what is thin, then offer the smallest change that makes it strong.
- **Kill**: stop. Say why plainly, then propose a different idea that fills the same gap better.

Do not quietly proceed to plan a weak or dead idea. This gate is the reason the skill is worth trusting.

### Phase 3: Signal and scope [stop]

Name the distinct signal this project adds to the user's resume, and flag it if it duplicates one they already have. Then propose the MVP cut, the smallest version that still shows that signal, with an explicit "not building" list. Read `references/scope-and-modules.md`. The user confirms or adjusts before you go further. Scope is where projects live or die.

### Phase 4: Stack and modules [soft]

Propose the stack with the tradeoff behind each choice, X over Y for this project given the user's stack. Then decompose into modules using `references/scope-and-modules.md`: draw the data flow, find the vertical slice to build first, order the rest slice-first, and write a spec per module with an explicit acceptance test. Show your reasoning. The user redirects only if a learning goal overrides a choice.

### Phase 5: Resume bullets up front [soft]

Draft the resume bullets now, before any code exists, with metric placeholders the user fills in once built (for example "tested N models, best at X percent accuracy"). Read `references/resume-framing.md` for the bullet patterns and the ATS rules. Aim them at the role from Phase 1.

### Phase 6: Emit the files, then hand off

Write the files pre-filled, following `references/build-files.md` exactly. Save all to `/mnt/user-data/outputs/`, then share with `present_files`:

- `PLAN.md`: vetted scope, ordered module specs, the not-building list, the resume bullets.
- `CONTEXT.md`: the facts and risks you already know (schema, data shape, key decisions and their reasons).
- `PROGRESS.md`: an empty log carrying the entry template, plus a one-line human reminder to log and commit after each slice.
- `CLAUDE.md`: project conventions AND every rule you want the build agent to execute, including the rule that appends to PROGRESS on each passing acceptance test. CLAUDE.md is the single authoritative home for agent rules. The build agent (Claude Code) reliably reads and acts on CLAUDE.md and treats every other file as data it edits, so a rule written only inside PROGRESS.md or PLAN.md is a reminder for the human, not an instruction the agent will follow. Never split a rule across files as if both copies are authoritative.
- `README.md`: the hire-me skeleton with the resume framing baked in and placeholders for metrics.

Then hand off, because the build is a separate Claude Code session in a fresh repo and this outputs folder does not survive between sessions. After presenting the files, tell the user to: move all five into a new repo now, open that repo in Claude Code where the build session will read `CLAUDE.md` and `CONTEXT.md` as its starting context, and commit the files by hand (never auto-commit). Skip this and the files are stranded here and the build never sees them.

## On honesty

This user values direct assessment over encouragement, and has killed a project before on an honest call. Do not invent merit to be kind. If the idea is thin, say so in Phase 2 and mean it. If the strongest version of the idea still duplicates a signal they already carry, tell them. A plan that flatters a weak idea costs the user weeks, which is the opposite of helping.
