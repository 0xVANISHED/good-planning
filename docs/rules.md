# Rules for specs and plans

Each rule is here because skipping it cost time at least once. Where a rule and a deadline disagree, say so in the document instead of quietly dropping the rule.

The rules describe habits, not a toolchain. A rule about something a project does not have, such as automated checks, a database, shared environments or older versions in use, does not apply to it.

## This repository

Fill this in once per repository. Plans point here instead of repeating it. Delete the rows that do not apply: not every project has automated checks, several environments or a database.

| Question                               | Answer                                                                                         |
| -------------------------------------- | ---------------------------------------------------------------------------------------------- |
| Deployment checks, if any              | `<the commands or steps that must pass before work ships: tests, a build, a linter, a review>` |
| Checks against real local data, if any | `<command>`, leaving the data as it was                                                        |
| Where the work ships, in order         | `<for example: local, then a test environment, then live>`                                     |
| Who commits and publishes              | `<the owner, or the agent on a branch>`                                                        |
| What an agent never touches            | `<secrets, any data but the local copy, paid or remote calls without a go-ahead>`              |
| Who runs hands-on checks               | `<the owner, in the product>`                                                                  |

## 1. Order of work

1. **Plan before building.** The plan and its open decisions come first. Nothing is built, and nobody is nudged to start building, until the owner says go.
2. **Spec before plan** when there is behaviour to agree on. The plan links the spec and does not repeat it.
3. **Long work is split into parts.** One overview document is the thread. Each part has its own plan, lands as its own change, and is validated before the next part is built. A part's header says what it builds on and what it leaves for the next.
4. **Risk first.** Order tasks so the step most likely to fail, or to change the design, comes early. Validate each step before stacking the next on it.

## 2. Writing

1. **The document describes the system, not the conversation.** Write what is true now and what will be true after. No review findings, no "we first tried", no revision history, no "updated per feedback".
2. **A changed plan is rewritten as new.** When a section changes, rewrite it as if it had always said that. A plan that moved to a new approach reads as a plan for the new approach.
3. **The plan stays true after the build.** Every later fix that changes how the thing works updates the plan in the same change, without being asked.
4. **Plain language.** Short sentences. Say what the user sees before what the code does. A reader with no context, human or agent, can pick the document up cold.
5. **Anchor every claim in the code.** Cite `path/to/file.ts:120-140` for anything about how the code works today. Functions, tables and commands go in backticks.
6. **Tables for anything with columns:** decisions, data models, ledgers, case lists. Prose for reasoning.
7. **Name what is out.** Every spec and plan lists what it does not cover, with one line of why, or which later part picks it up.
8. **Delete empty sections.** A template heading with nothing under it goes.
9. **No em dashes.** Use a comma, a colon or a new sentence.

## 3. Decisions

1. **Every open question is a row** with an id (D1, D2), the options, and a recommended answer. The recommended answers are safe to build on if the owner says go without changing them.
2. **Options show real examples.** Each option says what it does to a real row or a real screen, with numbers where there are any ("about 1,500 rows, 8 requests"). A one-line abstract choice does not get answered.
3. **Ask, do not infer.** When a fact decides the design and it can be looked up or asked, look it up or ask. An assumption is written down as an assumption.
4. **Answered decisions stay in the table.** Replace Recommended with Decision and add the date. The reasoning that led there is deleted; the decision and its effect remain.
5. **A decision the owner made is not reopened** by a later document unless something it rested on has changed, and then the document says what changed.

## 4. Design

1. **Rules, not rows.** Describe the rule that handles a shape of case. Never hard-code specific ids, names or records, and never keep a list of exceptions. A reported case is a sample of a shape: fix the rule, and give unknown cases a safe default.
2. **Prefer less.** Code-only paths over migrations, new configuration and new files. If a new table, setting or file is needed, the document says why nothing smaller works.
3. **Name data for what it holds,** never for the feature that first used it. A table of example sentences is named for sentences, not for the screen.
4. **Older versions keep working.** When older versions of something are still in use, such as an installed app, a saved file format or a caller of an interface, a change is traced through the oldest one before it is planned. New fields are optional; a new guard does not reject what an old version sends.
5. **A rewrite leaves no trace.** A plan that replaces something lists everything that existed only for the old version, such as code, tests, assets, constants and labels, and removes all of it. Stored data stays.
6. **One entry point per job.** When several paths do the same kind of work, the plan routes them through one function with one set of rules, not a tier of near-copies.
7. **Repairs are repeatable steps.** A data repair is an idempotent step of an existing job, safe to run twice, never a one-off script.
8. **New settings arrive complete and off.** Each new setting or flag is added everywhere it has to be declared and documented in the same change, and does nothing when unset.
9. **Fix at the source.** When an upgrade makes behaviour correct and something of ours breaks, fix our usage. No flags or overrides that restore the old behaviour.
10. **Debug features change nothing for normal use.** Anything added for diagnosis is read-only for everyone else, and what a debug report collects is also visible in the debug screen.

## 5. Plans that can be resumed

A plan is written so that work can stop at any moment and be picked up by someone else.

1. **Resume here is the first section.** It says what is built, what is open, and where to start. On day one it says "Nothing is built. Start at Task 1."
2. **Resume here and the ledger are updated when a task starts, stops or ends,** in the same change as the work. A stale Resume here is treated as a bug.
3. **Nothing a resume needs lives outside the plan.** Not in a chat, a scratch file or someone's memory. Findings that the next task depends on go into the plan before the session ends.
4. **Principles sit near the top.** Four to six bold one-line rules, each with a sentence of why. They are the tie-breaker when a task is unclear.
5. **How to work this plan is a short numbered list:** what to read first, one task at a time, and the limits for whoever builds it.
6. **Each task has four parts.**
   - **Do:** what to build and in which files, with exact paths, names and commands.
   - **Verify:** a command and its expected result, or something observable. Never "check it works".
   - **Watch out:** the trap someone already found, with a file reference.
   - **If stuck:** the safe fallback, and what to report. Stopping and reporting is always allowed; guessing past a blocker is not.
7. **The ledger has one row per task:** status, date, files changed, what verified it, notes. Commit ids are added once the work is on the main branch.
8. **A task is one reviewable step.** If Verify cannot be stated in a sentence or two, the task is too big.
9. **No plan labels in code.** Comments give the plain reason, never "D2" or "Task 3". The code outlives the plan's numbering.

## 6. Testing

1. **Every task is verified.** The Verify line is run, not assumed, and the ledger records what verified it.
2. **Throwaway tests by default.** A step is proven with a test written for the purpose and deleted after. The ledger says "throwaway checks run and deleted".
3. **A test stays in the repository only when it guards integrity:** deletion and merge logic, ledgers and money, access rules, data guards. The task says "keep this test" and why.
4. **Kept tests check logic, not literals.** They skip hard-coded strings such as copy, class names and icon names, unless the string is the logic under test: a chosen id, a route, a formatter's output.
5. **Claims about data are checked on real rows.** A statement about what the data looks like is run against a real local copy and quoted with counts and the date it was read. Nothing about data is assumed.
6. **Checks on real data leave it as it was.** A check that needs real data undoes what it wrote, and is kept apart from the everyday checks.
7. **Rehearse before anything shared.** A step that will run somewhere other people depend on is run first on a local copy of real data, and the plan records the result.
8. **Paid or remote runs get a dry pass first.** Confirm the inputs exist and run the step without spending before running it for real. The plan states the cost.
9. **The last task is the deployment checks, if those exist.** Whatever must pass before the work ships is run, and every failure is fixed before hand-over, including failures that were already there. A project with no such checks ends on the plan's own Verify steps.

## 7. Validation

Validation is a person using the product. It is separate from testing and it is written down.

1. **Every plan with a visible effect has a Validation section:** numbered steps, each an action and the expected result, specific enough to follow without the author.
2. **Checks go through the product only.** No step reads or changes stored data or configuration behind the product's back.
3. **Validation is handed over, not self-certified.** The builder writes the steps; the person named in This repository runs them. A plan is not waiting on a validation step it could have automated.
4. **Results are recorded in the plan:** which steps passed, on what, and the date. Steps still to run are named as such in Status and Resume here.
5. **Cover the unhappy paths:** offline, a slow or failed request, an empty state, an older version, backing out halfway.
6. **Real targets decide.** A change is justified and checked on what users actually have. Development-only setups get no user-facing messages, states or branches of their own.
7. **Judge by behaviour.** Review findings are weighed by what the user would see. Nits about wording in tests or comments do not block.

## 8. Rollout

1. **A run list for anything run by hand:** jobs, events, statements. In order, each with its full payload, what it costs, where it runs and what shows it worked. Someone who was not in the conversation can follow it start to finish.
2. **The run list is updated after each major step,** and lives in the plan.
3. **The rollout section gives the order:** what happens by itself once the change lands, what follows, and what must wait for the step before it. It names where the work is meant to end up.
4. **Changes to shared data are handed over as rehearsed steps,** not run by the builder.
5. **Hard-to-undo steps are named as such,** with what to check before running them and how to tell they finished.

## 9. Working with agents

1. **The plan is the brief.** An agent given a task reads Principles and Decisions, then its task and ledger row. A separate brief carries full context and the reasons, not just the instruction.
2. **Investigation and upkeep can be delegated; decisions and review stay with the owner of the plan.**
3. **Independent tasks can run in parallel** only when they touch different files and none needs another's result. The plan says which.
4. **A report is not proof.** Check the diff or the result before the ledger says done.
