# Planning documents

Two documents per piece of work, in this order, plus two supporting kinds.

| Document  | Answers                                                         | Lives in     | File name                        |
| --------- | --------------------------------------------------------------- | ------------ | -------------------------------- |
| Spec      | What is being built and why, and how it behaves                 | `specs/`     | `YYYY-MM-DD-<topic>-design.md`   |
| Plan      | How it gets built, task by task, and where the build stands     | `plans/`     | `YYYY-MM-DD-<topic>.md`          |
| Overview  | The thread through long work that spans several plans           | `plans/`     | `YYYY-MM-DD-<topic>-overview.md` |
| Reference | Lasting material that plans cite: rubrics, glossaries, research | `reference/` | `YYYY-MM-DD-<topic>.md`          |

The date is the day the document was started. The topic is the same in a spec and its plan, so the two sort together. A ticket id goes in the topic when there is one (`2026-01-12-abc-960-account-menu.md`).

Start from [templates/](./templates/) and follow [rules.md](./rules.md). Delete every template section that has nothing to say. An empty heading is worse than a missing one.

## When to write which

- **Spec, then plan** for anything with behaviour to agree on: a new feature, a change to what the user sees, a new table. The spec is approved before the plan is written. The plan links the spec and does not repeat it.
- **Plan only** for work where the design is small enough to sit inside the plan: a fix, a cleanup, an upgrade, a data repair. The plan then carries its own Problem and Design sections.
- **Overview plus parts** for long work. The overview is the thread. Each part gets its own plan and lands as its own change, and each part is validated before the next is built.
- **Nothing** for a change that one sentence describes and one commit delivers.

## The flow

1. **Write the spec.** Open questions go in its Decisions table, each with options and a recommendation.
2. **The owner answers the decisions.** The spec's status moves to approved.
3. **Write the plan.** Nothing is built yet. The plan ends with the owner saying go.
4. **Build one task at a time.** After each task, update the ledger and Resume here in the same change.
5. **Run the deployment checks,** if the project has them, and fix every failure.
6. **Hand over validation:** the numbered hands-on checks a person runs in the product.
7. **Roll out**, following the plan's run list for anything run by hand.
8. **Keep the plan true.** When a later fix changes how the thing works, the plan is updated so it still describes what exists.

## Statuses

| Where         | Values                                                                                                                                                   |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Spec `Status` | `Draft, pending review`, then `Approved for planning`, then `Implemented`                                                                                |
| Plan `Status` | One sentence with a date: `planned, not started (2026-01-07)`, `Tasks 1 to 3 built, Task 4 in progress (2026-01-09)`, `built and validated (2026-01-12)` |
| Ledger row    | `not started`, `in progress`, `built`, `done`, `blocked`. Add where it landed once it has, for example the commit: ``built, on main (`94e8c98`)``        |

`built` means the code is written and its Verify step passed. `done` means it is also validated where it will run.
