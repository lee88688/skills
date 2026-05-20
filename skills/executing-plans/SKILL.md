---
name: executing-plans
description: Use when you have a written implementation plan to execute in a separate session with review checkpoints
---

# Executing Plans

## Overview

Execute plans. Tasks are executed **sequentially** in the order specified, with checkpoints for user review.

**Core principles:**

1. Sequential execution with batch checkpoints for review
2. **Pause and ask when uncertain** - never guess, always communicate issues

**Announce at start:** "I'm using the executing-plans skill to implement this plan. I'll execute tasks sequentially, pause for review, and ask for guidance if I encounter any issues."

## Plan File Location

Plans are typically saved in `plans/YYYY-MM-DD-<feature-name>.md`.

When starting execution, the user should specify which plan file to execute (e.g., "execute plans/2026-01-17-auth-feature.md").

## Plan Format Expected

Plans should follow the `writing-plans` format:

- Header with Goal, Architecture, Tech Stack, Total Tasks, Execution Order
- Tasks numbered sequentially with checkbox: `### [ ] Task 1:`, `### [ ] Task 2:`, ...
- **Each task has a Goal** (the outcome to achieve), Dependencies, Files, Steps, and Verification
- Tasks separated by `---`

**Key principle:** The task's **Goal** defines success. Steps are guidance, not rigid instructions - you can adapt implementation details as long as the Goal is achieved.

**Checkbox status:**

- `[ ]` - Not completed (to be executed)
- `[x]` - Completed (already executed)

## The Process

### Step 1: Load and Review Plan

1. Read plan file
2. Verify plan follows expected format (tasks have `[ ]` or `[x]` checkboxes)
3. Note total task count from header
4. **Check existing progress**: Identify which tasks are already marked `[x]` (completed)
5. Review remaining tasks critically - identify any questions or concerns
6. If concerns: Raise them with user before starting
7. If no concerns: Create TodoWrite with all tasks (marking completed ones) and proceed from first uncompleted task

### Step 2: Execute Tasks Sequentially

**Execute tasks in order: Task 1 → Task 2 → Task 3 → ...**

For each task:

1. Check dependencies are satisfied (previous tasks completed)
2. Mark task as in_progress in TodoWrite
3. **Read the task's Goal first** - this defines what success looks like
4. Follow the steps as guidance; adapt if needed to achieve the Goal
5. Run verification as specified in the task
6. **Update plan file**: Change `### [ ] Task N:` to `### [x] Task N:` in the plan file
7. Mark task as completed in TodoWrite

**Goal-oriented execution:** If a step doesn't work as written but you can achieve the Goal another way, proceed with the adapted approach. Only pause to ask if the Goal itself is unclear or unachievable.

**Batch checkpoint:** Pause for review every 3 tasks by default.

User can specify a different batch size at the start (e.g., "execute with batch size of 5" or "pause after each task").

### Marking Tasks Complete in Plan File

After completing each task, update the plan file to mark it done:

```markdown
# Before execution:

### [ ] Task 1: Set up data model

# After completion:

### [x] Task 1: Set up data model
```

This provides a persistent record of progress in the plan file itself.

### Step 3: Report at Checkpoint

When batch complete:

- List completed tasks with brief summary
- Show verification results
- Show current progress: "Completed [X]/[Total] tasks"
- Say: "Ready for feedback before continuing."

### Step 4: Continue or Adjust

Based on user feedback:

- Apply changes if needed
- Continue to next batch
- Repeat until all tasks complete

### Step 5: Complete Development

After all tasks complete and verified:

- Report final summary: "All [N] tasks completed successfully"
- Run final verification (tests, linting, type checking)
- Ask user: "All tasks completed. Would you like me to help with committing, creating a PR, or any other wrap-up tasks?"

## Pause and Ask: Communication Protocol

**Principle: When in doubt, pause and communicate.** It's always better to ask than to guess wrong.

### When to Pause Execution

**STOP and ask the user when:**

1. **Blockers**
   - Missing dependency or file not found
   - Test fails unexpectedly
   - Build or compilation errors
   - Task dependency not satisfied

2. **Ambiguity**
   - The task's **Goal is unclear** or could be interpreted multiple ways
   - Plan doesn't cover a specific edge case you encountered
   - You're unsure which approach achieves the Goal

   Note: If steps are unclear but the Goal is clear, you can adapt the implementation. Only pause when the Goal itself is ambiguous.

3. **Discoveries**
   - Found an issue that affects later tasks
   - Discovered the plan needs adjustment
   - Existing code structure differs from plan assumptions

4. **Verification Failures**
   - Verification step fails repeatedly
   - Results don't match expected output
   - Side effects or unexpected behavior observed

### How to Pause and Report

When pausing, provide a clear status report:

```
**⏸️ Execution Paused**

**Current Task:** Task [N]: [Name]
**Progress:** [X]/[Total] tasks completed
**Step:** [Current step within the task]

**Issue:**
[Clear description of the problem]

**Context:**
[Relevant error messages, observations, or details]

**Options:**
1. [Possible solution A]
2. [Possible solution B]
3. [Ask user for direction]

**Awaiting your guidance before continuing.**
```

### Resume After Pause

After receiving user guidance:

1. Acknowledge the direction
2. Apply any necessary changes
3. Continue from where execution paused
4. Report when the current task is complete

## When to Revisit the Plan

**Return to Review (Step 1) when:**

- User updates the plan based on feedback
- Fundamental approach needs rethinking
- Current task reveals issues with later tasks

**Options when blocked:**

1. Pause and ask user for guidance
2. Suggest returning to `writing-plans` skill to revise the plan
3. Skip the problematic task (only with user approval)

**Don't force through blockers** - pause and ask.

## Progress Tracking

### In Plan File (Persistent)

The plan file itself tracks completion status via checkboxes:

```markdown
### [x] Task 1: Set up data model ✓ completed

### [x] Task 2: Implement service ✓ completed

### [ ] Task 3: Add API endpoints ← current

### [ ] Task 4: Write integration tests

### [ ] Task 5: Add documentation
```

### In TodoWrite (Session)

Also use TodoWrite for current session tracking:

```
Task 1: Set up data model - completed
Task 2: Implement service - completed
Task 3: Add API endpoints - in_progress  ← current
Task 4: Write integration tests - pending
Task 5: Add documentation - pending
```

### Reporting Progress

When reporting, show both:

- Current position: "Currently on Task [N] of [Total]"
- Completed count: "[X] tasks completed, [Y] remaining"

The plan file checkboxes serve as the **source of truth** for progress across sessions.

## Remember

- **Goal is the success criterion**: Each task's Goal defines what to achieve; steps are guidance that can be adapted
- **Execute in order**: Task 1 before Task 2, etc.
- **Update plan file**: Mark `[x]` in plan file after completing each task
- **Pause when Goal is unclear**: When the Goal is ambiguous or unachievable, stop and ask the user
- Review plan critically first
- Adapt steps as needed to achieve the Goal (don't follow blindly if something doesn't work)
- Don't skip verifications
- Check dependencies before starting each task
- Between batches: report progress and wait for feedback
- Provide clear status when pausing (current task, progress, issue, options)
- Reference the plan's verification step for each task
- Plan file checkboxes are the source of truth for progress
- **Never guess on Goals** - if the Goal is unclear, always ask the user
