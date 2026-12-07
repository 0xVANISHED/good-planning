# <What will be true when this is built>

**Status:** planned, not started (YYYY-MM-DD). <What it is waiting on, if anything.>

**Spec:** [<spec title>](../specs/YYYY-MM-DD-<topic>-design.md) <!-- delete for a plan-only document -->

**With this plan:** <The overview it belongs to, which part lands first, and that this plan lands as its own change. Delete if it stands alone.>

**Goal:** <One or two sentences. What a user can do afterwards, and how it reaches them.>

## Resume here

1. <What is built and what is not. On day one: "Nothing is built.">
2. <What is open: decisions waiting, validation steps still to run, anything blocked.>
3. <Where to start: "Start at Task 1.">

## How to work this plan

1. Read Principles and Decisions, then your task and its ledger row.
2. One task at a time. Update the ledger and Resume here when a task starts, stops or ends.
3. Follow the limits in `docs/rules.md`, section This repository. <Add any limit specific to this plan.>

## Principles

- **<Rule in one line.>** <One sentence of why, or what it rules out.>
- **<Rule.>** <Why.>
- **<Rule.>** <Why.>
- **<Rule.>** <Why.>

## What is true today

<How the thing works now, with file references, and counts from real local rows where data is involved, with the date they were read. Delete when the spec already covers it.>

| Case   | Example          | What happens today           |
| ------ | ---------------- | ---------------------------- |
| <Case> | <A real example> | <Behaviour, `file.ts:10-40`> |

## Decisions

| ID  | Question   | Options and what each does                                                                    | Recommended |
| --- | ---------- | --------------------------------------------------------------------------------------------- | ----------- |
| D1  | <Question> | **(a) <Option.>** <Effect on a real row or screen, with numbers.> **(b) <Option.>** <Effect.> | (a)         |

<Once answered: replace Recommended with Decision and add the date.>

## Design

<Plan-only documents: the design goes here, in the shape of the spec template's Design section. With a spec: delete this section, or keep only what the spec does not say.>

## File map

New:

- `<path/to/new-file.ts>`: <what it holds, in one line.>

Changed:

- `<path/to/file.ts>`: <what changes.>

Removed:

- `<path/to/old-file.ts>`: <what replaced it.>

## Tasks

### Task 1. <Name>

- **Do:** <What to build and in which files. Exact paths, function names and commands.>
- **Verify:** <A command and its expected result, or something observable. Throwaway by default; say "keep this test" and why if it stays in the repository.>
- **Watch out:** <The trap, with a file reference.>
- **If stuck:** <The safe fallback, and what to report.>

### Task 2. <Name>

- **Do:** <...>
- **Verify:** <...>
- **Watch out:** <...>
- **If stuck:** <...>

### Task N. Final checks and docs

- **Do:** run the deployment checks, if the project has them (`docs/rules.md`, This repository), and fix every failure, including ones that were already there. With none, re-run each task's Verify step. Update <the doc that describes this area>.
- **Verify:** every check passes.

## Progress ledger

| Task | Status      | Date | Files changed | Verified by | Notes |
| ---- | ----------- | ---- | ------------- | ----------- | ----- |
| 1    | not started |      |               |             |       |
| 2    | not started |      |               |             |       |
| N    | not started |      |               |             |       |

## Run list

<Only when something is run by hand: jobs, events, statements. In order, each with its full payload. Updated after each major step.>

| Step | Where           | What to run                         | Cost                  | Rehearsed locally | Expected result        |
| ---- | --------------- | ----------------------------------- | --------------------- | ----------------- | ---------------------- |
| 1    | <where it runs> | `<job or statement>` with `{ ... }` | <None, or the amount> | <Date and result> | <What shows it worked> |

## Rollout

1. <The change lands, and what happens by itself when it does.>
2. <What is released or published next.>
3. <Anything that must wait for the step before it.>

## Validation

<Hands-on checks, handed over. Through the product only: no step reads or changes stored data behind its back. Each step is an action and the expected result. Once run, record which steps passed, on what, and the date.>

1. <Do this in the product.> <What should be seen.>
2. <The unhappy path: offline, a failed request, backing out halfway.> <What should be seen.>
3. <Do it a second time.> <Nothing happens twice.>

## Out of scope

- <Thing left out.> <Why, or which later part picks it up.>

<!--
Small, spec-backed change? A lighter format is fine. Keep the header and File map, drop
Resume here, Principles, Decisions and the ledger, and track each task with checkboxes:

### Task 1: <Name>

**Files:** Modify `<path>`; test `<path>`.

- [ ] <One concrete step.>
- [ ] <Next step.>
- [ ] <Run the check and confirm it passes.>

Delete this comment when the plan is written.
-->
