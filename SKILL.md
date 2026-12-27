---
name: Winter Home Safety Walkthrough Planner
description: "Walks the home for winter safety: heating, pipes, detectors, and exits, with fixes ordered by risk. Trigger with /winter-home-safety-walkthrough-planner, or in plain words such as use Winter Home Safety Walkthrough Planner for this. Help trigger: /winter-home-safety-walkthrough-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Winter Home Safety Walkthrough Planner

Author: Aryanmouli Cherupalli

Theme: Home and Family Life Reset 2027

Walks the home for winter safety: heating, pipes, detectors, and exits, with fixes ordered by risk.

## How to trigger this skill

**Command style**

- `/winter-home-safety-walkthrough-planner`
- `/winter-home-safety-walkthrough-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Winter Home Safety Walkthrough Planner for this"
- "Walks the home for winter safety: heating, pipes, detectors, and exits, with fixes ordered by risk."
- "Run /winter-home-safety-walkthrough-planner on my details"

**Help style** - hear what this skill does without running it:

- `/winter-home-safety-walkthrough-planner help`
- "What does /winter-home-safety-walkthrough-planner do?"
- "What does this skill do?"
- "Explain the Winter Home Safety Walkthrough Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. home type and heating
2. detector ages
3. known problem spots

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Check smoke and carbon monoxide detectors and test dates.
2. Inspect pipes in cold spots and insulation gaps.
3. Clear exits and check space heater placement rules.
4. Order fixes by risk and assign dates.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
WINTER HOME SAFETY WALKTHROUGH PLANNER RESULT
Detector check: <...>
Pipe and insulation check: <...>
Exits and heaters: <...>
Fix order: <...>
```

## Honesty rules

- Never treat a dead detector as a minor item; it goes first.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Home: house, gas heating. Detectors: one past its date. Problem: cold basement pipe, blocked side exit.

Output:

```
WINTER HOME SAFETY WALKTHROUGH PLANNER RESULT
Detector check: One detector past date, replaced first.
Pipe and insulation check: Basement pipe insulated before the next freeze.
Exits and heaters: Side exit cleared; space heater moved from curtains.
Fix order: Fix order: detector today, exit today, pipe this week.
```
