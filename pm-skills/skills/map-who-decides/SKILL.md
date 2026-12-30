---
name: map-who-decides
description: Map the steps one piece of work goes through and mark who has to decide at each step. A person decides end to end, a person decides only on exceptions, or the step runs on rules. Use when someone says "map who decides", "where do I need to be in the loop", "which steps can agents run", "where does my attention go", or is planning how people and AI agents share a workflow.
---

# Map who decides

List the steps a piece of work goes through, and for each one answer a single question: who has to decide here?

The point is to find the few steps that need a person's full judgment, and to stop spending attention on the rest.

## Steps

### 1. Walk through a real one

Ask the person to walk through the last real feature or project they shipped, from the first signal to the announcement. Use what happened, not the process as it is written down.

Write each step as a verb and an output, for example "Scope: a one-page scope with what is out". Expect 8 to 14 steps. An example list from a product team, to show the level of detail only: signals, problem, scope, spec, tracking, tickets, build, QA, rollout, readout, comms. The person's list will differ.

### 2. Describe the decision at each step

For each step, fill in:

- **Decision**: what gets decided here
- **If it is wrong**: what breaks, and for whom
- **Time to notice**: how long before someone sees it is wrong
- **Cost to undo**: cheap (minutes, no one outside affected) or expensive

Ask the person when you cannot tell. Do not guess the cost to undo.

### 3. Classify each step

Put every step in one of three groups:

| Group | Meaning | What must exist |
|---|---|---|
| Person decides end to end | The judgment is the work | Nothing. This is where attention should go |
| Person decides on exceptions | Runs by itself, stops when a trigger fires | A written list of triggers |
| Runs on rules | No one is asked | A written rule or checklist that anyone can run |

Two tests keep the map honest:

- A step is "on exceptions" only if you can write its triggers down. If you cannot, it is still "end to end".
- A step "runs on rules" only if the rule or checklist exists today. If it does not, mark it "not ready" and name the missing rule.

### 4. Show today and the target

Add two columns: who decides today, and who should decide. Most people still touch more steps than the target says. Show that gap plainly. It is the work to do, not a failure.

### 5. Pick the next three moves

From the gap, choose the three steps that would free the most attention for the least risk. For each one, name the trigger list or checklist that has to be written first.

## Output

One table with these columns: step, decision, if it is wrong, cost to undo, today, target, what is missing. Below it:

- A one-line count: how many steps need a person end to end, how many on exceptions, how many run on rules
- The next three moves

## Rules for this skill

- Work from one real example. Do not describe an ideal process.
- Never move a step that touches pricing, legal terms, user data, or security out of "person decides" without the person saying so.
- If the person and the map disagree, the person is right. Update the map.
