---
name: review-writing-plans
description: Review and refine implementation plans produced with the writing-plans skill (plans/*.md) to ensure they are internally consistent (no contradictions), deduplicated (no repeated work items), and have a smooth sequential execution flow before running executing-plans.
---

# Review Writing Plans

## Start

Announce: "I'm using the review-writing-plans skill to review and refine the plan for consistency, deduplication, and smooth execution."

Ask the user for:

- The plan file path (prefer `plans/YYYY-MM-DD-<feature-name>.md`)
- Any constraints (must/avoid libraries, deadlines, risk tolerance)
- Whether they want (a) a review report only, or (b) an edited plan draft/file

## Workflow

### 1. Understand the Overall Goal

Load the plan and restate the plan header (Goal/Architecture/Tech Stack) in a few bullets to confirm understanding. The **Goal** in the header is the north star—everything else must serve it.

### 2. Goal Alignment Check (Most Important)

For each task, critically evaluate:

- **Does this task directly contribute to the overall Goal?** If not, it should be removed or the Goal needs revision.
- **Is the task's Goal clear and outcome-focused?** A good task Goal describes what is achieved, not how (the steps handle how).
- **Is the task necessary?** Could the overall Goal be achieved without it? Avoid "nice-to-have" tasks that add scope creep.
- **Is the task sufficient?** After completing all tasks, will the overall Goal actually be achieved? Are there gaps?

Ask: "If I complete all these tasks, will I have achieved the stated Goal? Nothing more, nothing less?"

### 3. Architecture & Tech Stack Consistency

- Do the tasks actually implement the Architecture described in the header?
- Are the Tech Stack choices reflected in what the tasks use?
- If tasks deviate from header decisions, either fix the tasks or update the header.

### 4. Code Detail Level Review

Check that code detail matches task complexity (per `writing-plans` guidelines):

| Level               | When to Use                           |
| ------------------- | ------------------------------------- |
| Description only    | Simple config, standard operations    |
| Signature/Structure | API design, data models               |
| Key snippets        | Business logic, state management      |
| Near-complete       | Complex algorithms, error-prone logic |

Flag tasks where detail level seems mismatched (over-specified simple tasks, under-specified complex ones).

### 5. Contradiction & Conflict Detection

- Dependencies that point forward or create cycles
- Tasks that conflict on the same artifact (create vs delete, competing approaches)
- Verification that doesn't match task deliverables

### 6. Deduplication

- Merge tasks with the same outcome or same deliverables
- Consolidate repeated setup/verification steps

### 7. Execution Flow Smoothing

- Ensure each task leaves the repo in a working state
- Order by natural dependency: schema/types → services → UI → integration → docs
- Keep steps bite-sized (single, verifiable action)

## Output

Structure output using numbered headings for each category, allowing point-by-point discussion and response:

### 1. Goal Alignment Issues

Tasks that don't serve the overall Goal, or gaps where the Goal won't be achieved.

Format example:

```
1.1 [Task X] Task's connection to overall Goal unclear
    - Issue: ...
    - Suggested fix: ...

1.2 [Gap] Missing task to implement Y functionality
    - Issue: ...
    - Suggested fix: ...
```

### 2. Blocking Issues

Must-fix items before execution (contradictions, missing critical tasks).

Format example:

```
2.1 [Task A vs Task B] Conflict detected
    - Issue: ...
    - Suggested fix: ...

2.2 [Task C] Dependency error
    - Issue: ...
    - Suggested fix: ...
```

### 3. Improvements

Non-blocking suggestions (better ordering, consolidation opportunities).

Format example:

```
3.1 [Task D, E] Can be merged
    - Reason: ...
    - Suggestion: ...

3.2 [Task F] Recommended reordering
    - Reason: ...
    - Suggestion: ...
```

### 4. Proposed Edits

Based on user preference:

- If user wants an edited plan: provide a revised plan draft that preserves the `writing-plans` structure and updates `Total Tasks` and dependencies.
- If user only wants guidance: list exact edits referencing Task numbers and sections.
