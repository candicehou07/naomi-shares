---
name: distill-my-taste
description: Turn a person's review judgment into written rules an agent can apply. Produces principles, a kill list, and tie-breakers, then tests them against the person's own past calls. Use when someone says "distill my taste", "write down my review rules", "make a taste profile", "teach an agent to review like me", or wants designs, specs, or copy reviewed the way they would review them.
---

# Distill my taste

Turn what a person rejects and approves in reviews into rules that someone else, or an agent, can apply without asking them.

An agent can only use the taste that has been put into words. The job here is to get the words right, then prove they match the person's real decisions.

## What you need from the person

Ask for real review evidence before writing anything. Good sources:

- Comments they left on designs, specs, pull requests, or copy
- Drafts they rejected, with the reason if they remember it
- Before and after versions of work they sent back
- Decisions where they picked one good option over another

Aim for 15 to 30 pieces of evidence. If they have fewer than 10, say the rules will be thin and ask for more, or interview them with the questions in step 4.

Read a connected tool (docs, chat, tracker) only if the person points you to it. Never invent a past decision or a preference. If you infer something, mark it as inferred.

## Steps

### 1. Collect and sort

List every piece of evidence in one table: what was reviewed, what they said, and whether it was a reject, a change request, or an approval. Keep their exact words.

### 2. Write the principles

Group the evidence by what it protects. For each group write one principle:

- One sentence that states the rule
- One sentence on why it matters to this person
- One example that passes and one that fails, taken from the evidence

Stop at 5 to 8 principles. If two principles would catch the same thing, merge them.

### 3. Write the kill list

List what this person rejects on sight. Each item must be checkable by a stranger in under a minute. "Feels cluttered" is not checkable. "More than one primary button on a screen" is.

Keep it to 10 to 15 items. Put the most frequent ones first.

### 4. Write the tie-breakers

Find the places where two good goals conflict, for example speed against polish, or a simple default against a flexible setting. For each conflict, ask the person a forced choice with a concrete case, and record which side wins and when it flips.

Write 4 to 6 tie-breakers in the form: "When A and B conflict, choose A, unless C."

### 5. Test against past calls

Hold back 5 to 10 past decisions you did not use above. Apply the rules to each one without looking at what the person decided. Then compare.

Report:

- How many calls the rules matched
- Each miss, with the rule that caused it or the rule that is missing
- Any case where the person now disagrees with their own past call

Fix the rules for each miss and run the test again. Do not hand over rules that match fewer than 8 out of 10 calls without saying so.

### 6. Hand over the profile

Deliver one markdown document with:

1. Version number and date
2. Principles
3. Kill list
4. Tie-breakers
5. Test result: matched calls out of total
6. Open questions the evidence could not answer

Keep it to about one page. A profile nobody reads is not applied.

## Rules for this skill

- Use the person's own words wherever possible.
- Every rule must be something another reviewer can check.
- Mark anything you inferred. Ask before treating it as a rule.
- Taste keeps changing. Suggest they rerun the test every month or after any review where the rules got it wrong, and bump the version each time.
