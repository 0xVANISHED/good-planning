# <Area>: <what changes, in the user's words>

**Date:** YYYY-MM-DD

**Status:** Draft, pending review

**Branch:** `feat/<topic>`

**Ticket:** <id> <!-- delete if none -->

**Builds on:** [<earlier spec>](../specs/YYYY-MM-DD-<topic>-design.md) <!-- delete if none -->

## Problem

<What is wrong or missing today, as the user meets it. Two or three short paragraphs. If a second problem sits under the first, say so and name it.>

<How the code produces that today, with references:>

- <What happens, and where: `path/to/file.ts:40-72`.>
- <What happens, and where.>

## Goal

<One paragraph, or a short numbered list of outcomes. Each outcome is something a person can see or check.>

1. <Outcome.>
2. <Outcome.>

## Out of scope

- <Thing not covered.> <One line of why, or where it is handled instead.>
- <Thing not covered.> <Why.>

## Decisions

<Open questions for the owner. Once answered, keep the table, replace Recommended with Decision and add the date.>

| ID  | Question                    | Options and what each does                                                                                | Recommended |
| --- | --------------------------- | --------------------------------------------------------------------------------------------------------- | ----------- |
| D1  | <The question, in one line> | **(a) <Option.>** <What it does to a real row or screen, with numbers.> **(b) <Option.>** <What it does.> | (a)         |
| D2  | <Question>                  | **(a)** <...> **(b)** <...>                                                                               | (b)         |

## Design

<One numbered subsection per part of the change. Each says what happens today, what changes, and what protects it.>

### 1. <First part>

**Today.** <How it works now, with file references.>

**Change.** <What it becomes.>

- <Specific change: the type, function or column, and where it lives.>
- <Specific change.>

**Guard.** <The check that catches the bad case, and what the user sees when it trips. Delete if none.>

### 2. <Second part>

<...>

### Data model

<Only when stored data changes. Tables are named for the data they hold, not the feature.>

| Column     | Type                         | Meaning         |
| ---------- | ---------------------------- | --------------- |
| `<column>` | <type, null or not, default> | <What it holds> |

- <Access rules, indexes, and where this data is shared.>

## Older versions

<What an older version still in use (an installed app, a saved file, a caller) does when it meets this change, and why it keeps working. Delete if there are none.>

## Error handling

| Case                                                         | What the user sees | What the code does |
| ------------------------------------------------------------ | ------------------ | ------------------ |
| <Offline, empty result, failed request, backing out halfway> | <Visible result>   | <Behaviour>        |

## Known limits

- <Something this design does not solve, stated plainly, with the reason it is acceptable.>

## Testing

- <What is covered by a test that stays in the repository, and why it is worth keeping.>
- <What is proven with throwaway checks during the build.>
- <What is validated by hand in the product.>

## Rollout

<Only when the order matters: what has to land, be released or be run by hand, and in what sequence. Numbered steps.>
