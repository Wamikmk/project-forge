# Contributing

Thanks for looking. A few things about how this skill is built before you open a PR.

## What this skill is

Forge is a planning skill. It vets an idea, scopes it, and emits working-memory files for a later Claude Code build. It does not write project code, and PRs that push it toward implementing projects will not be merged. That line is intentional.

## What tends to get merged

- **Sharper vetting.** A clearer threshold, a better signal-gap check, a failure mode the rubric misses. The vet gate in `references/vetting.md` is the most load-bearing part of the skill.
- **Better resume framing.** Bullet patterns that survive a real ATS or a real recruiter skim. Evidence beats opinion here.
- **Tighter scope heuristics.** Anything in `references/scope-and-modules.md` that helps cut faster to the smallest shippable slice.
- **Bug fixes in the emitted file templates** (`references/build-files.md`), especially anything that breaks the authority principle (one rule, one authoritative home, in `CLAUDE.md`).

## What tends not to

- Making the skill "more flexible." The six-phase order and the kill-gate are rigid on purpose. Flexibility produced plans that flattered weak ideas.
- Turning forge into a code generator.
- Generic prompt tweaks with no example of a run that got better.

## How to test a change

Run the skill on a real idea before and after your change. The most convincing PR shows a run where the old behavior planned an idea it should have killed (or killed one it should have planned) and the new behavior gets it right. Paste both transcripts.

## Filing issues

The single most useful issue: a run where the verdict was wrong, or the plan came out generic enough that it would fit any project. Include the idea you gave it and what it produced. Specific failures beat general feedback every time.
