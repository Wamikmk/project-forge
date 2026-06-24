# Scope and Modules

Used by Phase 3 (scope) and Phase 4 (modules). Scope is where projects die: the common failure is not a bad idea but a good idea inflated until it never ships. This file exists to cut the idea to the smallest thing that still proves the signal, then slice it so the user reaches a working result fast.

## Cutting scope (Phase 3)

Start from the signal, not the feature list. The MVP is the smallest version that still demonstrates the signal named in vetting. Everything that does not serve that signal is out of the first cut.

Then write the **not-building list** explicitly. This is the part that actually protects scope, because the temptation to add "just one more thing" arrives at session three, and a written boundary is what you point at to say no. List the obvious tempting features and mark each as later or never. An MVP cut with no not-building list has not really been cut.

A good cut passes two tests: it still shows the signal in full, and it is reachable solo in the time the user has. If it fails the second test, cut harder. Do not extend the timeline.

## Drawing the data flow (Phase 4)

Before naming modules, sketch the flow in one line: input, the transforms it passes through, the output. For example: raw user events, then a score per user, then a routed action, then generated outreach. Modules fall out of the flow naturally, and a module that does not sit on the flow is probably not in the MVP.

## Slicing: vertical, not horizontal

Order the build as **vertical slices**, not horizontal layers. A vertical slice is a thin path that runs end to end and produces a real, checkable output, even if every stage is minimal. A horizontal layer (build the whole data layer, then the whole logic layer, then the whole interface) leaves the user with nothing that works until the very end, and integration is exactly where projects break.

So the first slice is the thinnest end-to-end thing that produces a visible result. It pays down integration risk first and gives the user something real to show early. Each later slice adds one more end-to-end capability, not a disconnected layer. Order the modules slice-first on this logic, and say why slice one comes first.

## Module spec template

Write one spec per module. Keep each tight. The acceptance test is required, not optional, because the build files hook progress logging to passing acceptance tests, so a module with no acceptance test has nothing to log against.

```
### Module: [name]
- Purpose: [the one job this module does, in a sentence]
- Inputs: [what it consumes]
- Outputs: [what it produces]
- Depends on: [earlier modules, or "none"]
- Acceptance test: [the concrete check that says this module works, e.g. "given input A it returns B", or "endpoint returns 200 with the scored list"]
- Slice: [which vertical slice this belongs to, and its order]
```

A good acceptance test is something the user or the build agent can run and get a yes or no from, not "it looks right." That objectivity is what makes the PROGRESS log meaningful later.
