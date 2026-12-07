# Setup instructions for an agent

You were pointed here to set up planning docs in the repository you are working in (the user's repository), using this one (good-planning) as the source. Follow the steps in order.

Read this repository's `README.md` and everything under its `docs/` folder first. The goal is to copy that docs structure into the user's repository and fit it to their project, so that every later spec and plan can be written and resumed by someone with no context. The rules in `docs/rules.md` are habits, not a toolchain: anything the user's project does not have is left out, not invented.

## Step 1. Look before asking

Read the user's repository: its README, agent instruction files, build and package files, any automation, and any existing docs folder. Work out what you can about what the project is, how it is checked, and how it ships.

## Step 2. Ask the user

Ask the questions below, in this order, one at a time. For each, say what you found in step 1 and offer it as the suggested answer, so the user can confirm or correct it. If an answer is "we don't have that", accept it and move on. Do not write any files yet.

1. What is this project, in a sentence or two, and who uses the result?
2. Where should the planning docs live? (`docs/` at the root, or a subfolder such as `docs/planning/` if `docs/` is already used.)
3. Are there deployment checks: anything that must pass before work ships, such as tests, a build, a linter or a review? If so, what exactly is run?
4. Is there real data the work depends on? If so, is there a local copy to check against, and what must never be read or changed?
5. Where does finished work end up, and in what order does it get there? (One place, or several such as test then live.)
6. Are older versions of anything still in use that changes must keep working with: an installed app, a saved file format, callers of an interface?
7. Who commits and publishes: the user, or the agent? Any rules about branches or messages?
8. What must an agent never touch or do without asking? (Secrets, paid or remote calls, shared systems.)
9. Who does the hands-on checking of finished work, and on what?
10. Is there a ticket system whose ids should appear in file names?
11. Which agent instruction file should carry the pointer to these rules? (`CLAUDE.md`, `AGENTS.md`, or another.)
12. Do any of the rules in `docs/rules.md` not fit how the user works? Which should be dropped or changed, and is there a rule of their own to add?

## Step 3. Confirm

Show the user a short summary of what you will write and where, and wait for their go.

## Step 4. Write the scaffolding

- Copy the docs structure to the place from question 2, including the empty `specs`, `plans` and `reference` folders.
- In `rules.md`, fill in the "This repository" table from the answers and delete the rows that do not apply. Remove or adjust any numbered rule that questions 3 to 6 and 12 showed does not fit, and add the user's own. Keep the rule numbering tidy.
- In the templates, replace generic placeholders with the project's real values where the answers gave them: the checks to run in the last task, the ticket id format, where the work ships. Remove template sections this project will never use.
- Add the "Planning documents" block from this repository's README to the instruction file from question 11, with the paths corrected.
- Do not copy this file or this repository's root README.
- Do not write a spec or a plan, and do not commit, unless the user asks.

## Step 5. Report

Tell the user what you wrote, which rules and sections you dropped and why, and anything you were unsure of.
