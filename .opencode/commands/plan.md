Create or update a task plan for: $ARGUMENTS

First, reconstruct relevant memory context by reading:
1. `memory/INDEX.md`
2. The relevant project's OVERVIEW.md (if applicable)
3. `memory/plans/INDEX.md` to check for existing plans
4. Any existing ACTIVE.md for the relevant project

Then:

**If creating a new plan:**
1. Copy `templates/plan.md` to `memory/plans/<project>/ACTIVE.md` (create directories as needed)
2. Decompose the goal into 3-7 concrete steps
3. For each step, identify the files and components involved
4. Add "Context Breadcrumbs" — links to memory documents that provide relevant context
5. Add "Checkpoints" — verification points between steps
6. Define clear completion criteria
7. Update `memory/plans/INDEX.md` to list the new active plan
8. Update `memory/INDEX.md` Recent Breadcrumbs

**If updating an existing plan:**
1. Read the current ACTIVE.md
2. Update step statuses, add notes, adjust as needed
3. If the plan is complete, move it to `memory/plans/<project>/archive/` with a date prefix and remove from INDEX.md active plans

Present the plan when done.
