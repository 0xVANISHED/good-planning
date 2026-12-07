# good-planning

A docs structure for planning software work: a spec that says what is being built and why, a plan that says how it gets built and where the build stands, and a set of rules that keep both useful to a person or an agent who was not in the room.

It is scaffolding for a new repository's docs.

## Getting started

Open your coding agent in your repository and paste this:

```text
Read https://github.com/0xVANISHED/good-planning and follow its SETUP.md to set up planning docs in this repository.
```

The agent reads this project, looks at your repository, asks you a short list of questions one at a time (anything you do not have is skipped), shows you what it will write, and then writes the scaffolding. The full instructions it follows are in [SETUP.md](./SETUP.md). If you have this project cloned, give the local path instead of the URL.

### Manual setup

1. Copy `docs/` into the repository root. If the repository already has a `docs/` folder, copy the contents into a subfolder such as `docs/planning/` and keep the four folders together.
2. Open `docs/rules.md` and fill in the section **This repository**: whatever applies of the deployment checks, where the work ships, who commits, and what an agent may not touch. Leave out the rows that do not apply. Every plan points at that section instead of repeating it.
3. Add the pointer below to the file your coding agent reads on every session (`CLAUDE.md`, `AGENTS.md` or similar), so plans and specs follow the rules without being asked.
4. Write the first spec from the template.

```markdown
## Planning documents

Specs live in `docs/specs/`, plans in `docs/plans/`. Before writing or changing either,
read `docs/rules.md` and start from the matching file in `docs/templates/`.

- Plan before building: write the plan and the open decisions first, and build nothing
  until told to go.
- When building from a plan, read its Resume here section first, work one task at a
  time, and update the ledger and Resume here in the same change as the task.
- When a later fix changes how something works, update its plan, unasked.
```

## What is in here

| Path                                                                         | What it is                                                                                                 |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| [SETUP.md](./SETUP.md)                                                       | The instructions an agent follows to set this up in your repository                                        |
| [docs/README.md](./docs/README.md)                                           | The structure: which document to write, where it lives, how it is named, and the flow from idea to shipped |
| [docs/rules.md](./docs/rules.md)                                             | The rules every spec and plan follows: writing, decisions, resuming, testing, validation, rollout          |
| [docs/templates/spec-template.md](./docs/templates/spec-template.md)         | A spec, ready to fill in                                                                                   |
| [docs/templates/plan-template.md](./docs/templates/plan-template.md)         | A plan, ready to fill in                                                                                   |
| [docs/templates/overview-template.md](./docs/templates/overview-template.md) | The thread document for work that spans several plans                                                      |
| `docs/specs/`, `docs/plans/`, `docs/reference/`                              | Empty folders where the documents go                                                                       |

## The idea in five lines

1. A spec is agreed before a plan is written. A plan is agreed before anything is built.
2. A plan can be picked up cold. Its first section says what is built, what is open and where to start.
3. Every task says what to do, how to prove it worked, what trap to avoid and what to do when stuck.
4. The documents describe the system, not the conversation that produced them.
5. Work is not ready to hand over until the project's deployment checks pass, if it has any, and the hands-on checks are written down.
