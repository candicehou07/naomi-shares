---
name: decision-lanes
description: Sort a decision into one of four lanes by how expensive it is to undo and who it touches, then say what should happen next. Lanes are just do it, default with a deadline, pass a checklist first, or bring it to a person with options. Use when someone says "which lane is this", "does this need my review", "triage these decisions", "my review queue is too long", or wants fewer decisions to reach them.
---

# Decision lanes

Attention is a budget. Two questions decide whether a decision should reach a person:

1. **How expensive is it to undo?**
2. **Who does it touch?** Internal only, or users or money.

That gives four lanes. Only one of them needs a person's full attention.

## The four lanes

| | Cheap to undo | Expensive to undo |
|---|---|---|
| **Touches users or money** | **Default, with a deadline.** It runs unless someone objects in time. Example: a change behind a flag, an internal beta. | **Comes to a person.** Options, a recommendation, the cost. Example: a full rollout, pricing, legal terms, user data. |
| **Internal only** | **Just do it.** Nobody is asked. A person samples some each week. Example: ticket cleanup, formatting, first drafts. | **Pass a checklist first.** Anyone can run it. A fail stops it. Example: shared code, a signed-off checklist. |

## Steps

### 1. State the decision

Write the decision in one sentence that starts with a verb. If it bundles several decisions, split them and sort each one.

### 2. Answer the two questions

- **Cost to undo**: what it takes to reverse it, and whether anything is lost for good. Cheap means minutes of work and nothing outside the team has changed.
- **Who it touches**: whether a user, a customer, or money is affected before someone could reverse it.

If you cannot tell, ask. If no one is there to ask, choose the more careful answer and say that you did.

### 3. Try to make it cheaper to undo

Before sending anything to a person, check whether the decision can move to a cheaper lane:

- Put it behind a flag
- Ship it as a draft
- Cut the scope to a smaller group or a smaller change

This is the best way to free attention. Reviewing faster does not do it. If one of these works, say which, and sort the smaller decision instead.

### 4. Say what happens next

- **Just do it**: do it, and add it to a log a person can sample.
- **Default, with a deadline**: state the default, who can object, and by when. If no one objects, it runs.
- **Pass a checklist first**: name the checklist. If none exists, say so and treat the decision as "comes to a person" until one does.
- **Comes to a person**: write a brief of five lines or fewer: the decision, two or three options, your recommendation, the cost of being wrong, and the deadline.

## Sorting a batch

For a list of decisions, return one table: decision, cost to undo, who it touches, lane, next step. Then add:

- A count per lane
- Any kind of decision that reached a person more than twice. Propose a rule or checklist that would move it to another lane next time.

## Rules for this skill

- Pricing, legal terms, user data, and security are never cheap to undo.
- When in doubt between two lanes, pick the more careful one.
- Do not decide for the person in the "comes to a person" lane. Recommend, then wait.
- A decision already made is not sorted. Sort before acting.
