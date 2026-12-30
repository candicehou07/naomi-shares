---
name: qa-checklist-from-code
description: Write a QA checklist for a feature from what the code really does, cross-checked against the spec or ticket. Covers core user journeys, edge cases, and error handling as short items a tester can record on video. Use when someone says "write the QA checklist", "what should we test before launch", "QA this feature", "check the checklist against the spec", or wants an existing checklist reviewed and trimmed.
---

# QA checklist from code

Write the checklist from what the code does today. A checklist written from the spec alone tests what was planned, and misses what was built.

## What you need

- **The code**: a branch, a pull request, or the paths that hold the feature
- **The spec or ticket**, if there is one
- **Designs**, if there are any

If you cannot read the code, say so first. Then work from the spec and label the whole checklist "not verified against code".

## Steps

### 1. Read the code

Find and note:

- Entry points: where a user starts the feature
- States: empty, loading, partial, full, disabled
- Flags and permissions: who sees it, and what differs by role or plan
- Limits: sizes, counts, lengths, timeouts
- Error paths: what happens when a request fails, input is invalid, or the user leaves midway

Only write down behavior you read in the code. Do not assume a behavior because it is common.

### 2. Compare with the spec

List every place where the code and the spec disagree, in a separate section named "Mismatches". Give both sides: what the spec says, and what the code does. Do not pick a winner. A person decides which one is right.

### 3. Write the items

Group items under three headings: **Core journeys**, **Edge cases**, **Error handling**.

Each item:

- Starts with a verb
- States the starting condition when it matters
- Has one action and one result a tester can see
- Is short enough to record in one take, about 20 words or fewer

Good: "With an empty cart, open checkout. The page shows the empty state and no pay button."

Not good: "Verify checkout works correctly in all cases."

Mark the items that must pass before launch.

### 4. Trim

- Remove duplicates and merge items that test the same path
- Move anything a unit test covers better to a short "Leave to automated tests" list
- Aim for 10 to 25 items. A longer list gets skimmed

### 5. Review an existing checklist

When the person gives you a checklist that already exists, run steps 1 and 2, then report:

- Items that no longer match the code
- Behavior in the code with no item
- Items to merge or cut

Show the changes before rewriting the checklist.

## Output

1. Mismatches between code and spec, if any
2. The checklist under the three headings, must-pass items marked
3. Leave to automated tests
4. What you could not verify, and why

## Rules for this skill

- Every item must trace to code you read or to a line in the spec. Note which.
- Write for a tester who has not read the spec.
- Never mark an item as passed. This skill writes the checklist. A person or a test run decides the result.
