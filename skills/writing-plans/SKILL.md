---
name: writing-plans
description: Use when you have a spec or requirements for a multi-step task, before touching code
---

# Writing Plans

## Overview

Write comprehensive implementation plans through iterative discussion with the user. The goal is to produce a detailed, executable plan that can be followed step-by-step in a separate execution session.

**This is a collaborative planning process** - continuously discuss with the user to refine requirements, clarify ambiguities, and ensure the plan is complete before execution.

**Announce at start:** "I'm using the writing-plans skill to create the implementation plan. Let's discuss and refine the plan together."

**Save plans to:** `plans/YYYY-MM-DD-<feature-name>.md`

## Planning Process

### Phase 1: Requirements Gathering

1. Understand the user's goal and requirements
2. Ask clarifying questions about scope, constraints, and preferences
3. Identify potential technical challenges or decision points

### Phase 2: Architecture Discussion

1. Propose high-level architecture approach
2. Discuss trade-offs with the user
3. Reach agreement on the technical direction

### Phase 3: Task Breakdown

1. Break down into sequential, executable tasks
2. Review each task with the user for completeness
3. Ensure dependencies between tasks are clear

### Phase 4: Detail Refinement

1. Add code with appropriate detail level based on task type (see Code Detail Guidelines)
2. Specify exact file paths and commands
3. Review and iterate until the user is satisfied

## Bite-Sized Task Granularity

**Each step is one action (2-5 minutes):**

For TDD approach:

- "Write the failing test" - step
- "Run it to make sure it fails" - step
- "Implement the minimal code to make the test pass" - step
- "Run the tests and make sure they pass" - step

For non-TDD tasks (config, setup, refactoring):

- "Create/modify the file" - step
- "Verify it works" - step

**Adapt the step structure to fit the task type.**

## Plan Document Header

**Every plan MUST start with this header:**

```markdown
# [Feature Name] Implementation Plan

**Goal:** [One sentence describing what this builds]

**Architecture:** [2-3 sentences about approach]

**Tech Stack:** [Key technologies/libraries]

**Total Tasks:** [N tasks]

**Execution Order:** Sequential (Task 1 → Task 2 → ... → Task N)

---
```

This header provides execution context for the `executing-plans` skill.

## Task Structure

Each task should be self-contained and executable in sequence. The `executing-plans` skill will follow these tasks one by one and mark them complete in the plan file.

**Task Checkbox Format:**

- `[ ]` - Task not started or in progress
- `[x]` - Task completed

```markdown
### [ ] Task 1: [Component Name]

**Goal:** [1-2 sentences describing what this task achieves - the outcome, not the steps]

**Dependencies:** None

**Files:**

- Create: `exact/path/to/file.ts`
- Modify: `exact/path/to/existing.ts`
- Test: `exact/path/__test__/file.test.ts`

**Step 1: [Action description]**

[Code or command]

**Step 2: [Action description]**

[Code or command]

**Verification:** [How to verify this task is complete - e.g., test passes, command output, behavior check]

---

### [ ] Task 2: [Next Component Name]

**Goal:** [What this task achieves]

**Dependencies:** Task 1

...
```

**Note:** Steps within a task are flexible. Use as many steps as needed. The key is each step should be a single, verifiable action. Implementation details may vary during execution, but as long as the **Goal** is achieved, the task is successful.

### Task Format Rules

- **Checkbox in heading**: Every task heading MUST include `[ ]` checkbox: `### [ ] Task N: [Name]`
- **Goal is required**: Every task MUST have a **Goal** field describing the outcome (not the steps)
- **Sequential numbering**: Task 1, Task 2, Task 3...
- **Separator between tasks**: Use `---` to separate tasks for clarity
- Each task should complete a logical unit of work
- Later tasks can depend on earlier tasks being complete

### Example Plan Structure

```markdown
# Feature Implementation Plan

**Goal:** Build user authentication feature

**Architecture:** Use JWT tokens for stateless auth, store refresh tokens in database

**Tech Stack:** TypeScript, drizzle-orm, vitest

**Total Tasks:** 3 tasks

**Execution Order:** Sequential (Task 1 → Task 2 → Task 3)

---

### [ ] Task 1: Set up data model

**Goal:** Define the database schema for storing user credentials and refresh tokens, enabling persistent auth data storage.

**Dependencies:** None

**Files:**

- Create: `src/main/db/schema/auth.ts`
- Test: `src/main/db/__test__/auth.test.ts`

**Step 1:** ...

**Verification:** Schema can be imported without errors

---

### [ ] Task 2: Implement service layer

**Goal:** Provide auth business logic (register, login, token refresh) that can be called by API endpoints.

**Dependencies:** Task 1

...

---

### [ ] Task 3: Add API endpoints

**Goal:** Expose auth capabilities through IPC handlers so the frontend can authenticate users.

**Dependencies:** Task 2

...
```

## Code Detail Guidelines

Code in plans serves as supplementary description to clarify intent and approach. Choose the appropriate level of detail based on task type:

### Detail Levels

| Level                   | Description                                             | Use Cases                             |
| ----------------------- | ------------------------------------------------------- | ------------------------------------- |
| **Description only**    | Text explanation, no code needed                        | Simple config, standard operations    |
| **Signature/Structure** | Type definitions, interface signatures, data structures | API design, data models               |
| **Key snippets**        | Code snippets for core logic                            | Business logic, state management      |
| **Near-complete**       | Close to full implementation                            | Complex algorithms, error-prone logic |

### Common Scenarios Reference

**Description only:**

- Installing dependencies: `pnpm add xxx`
- Simple file creation/deletion
- Standard git operations
- Running test/build commands

**Signature/Structure:**

- Database schema definition → table structure and field types
- TypeScript interface/type definitions → complete type signatures
- API endpoint design → path, parameters, return types
- React component props → props interface definition

**Key snippets:**

- Service layer business logic → core processing flow
- State management logic → key parts of state updates
- Data transformation/mapping → core logic of transform functions
- Conditional/branching logic → key if/switch structures

**Near-complete code:**

- Complex algorithm implementations (sorting, searching, graph algorithms, etc.)
- Concurrency/async control logic
- Complex regular expressions
- Security-related code (encryption, authentication)
- Entirely new patterns with no similar reference in the project

### Simplification Principles

1. **Simplify when reference exists**: Similar implementation already in project → brief description + reference file path
2. **Simplify standard patterns**: Industry-standard approaches → describe intent only
3. **Detail when ambiguous**: Multiple implementation approaches with significant differences → specify which one and provide code

## Remember

- **Goal is the anchor**: Each task's Goal defines success; implementation details may vary during execution as long as the Goal is achieved
- Exact file paths always
- Code detail level based on task type (see Code Detail Guidelines above)
- Exact commands with expected output
- DRY, YAGNI
- TDD is recommended but not required - adapt step structure to the task

## Plan Mode Focus

**In plan mode, focus solely on refining the plan through iterative discussion. Do not execute code:**

### Core Principles

1. **No code changes** - Plan mode is only for discussing and refining the plan, not for making actual code modifications
2. **No switching to execution mode** - Do not proactively suggest or switch to Agent mode until the plan is fully refined
3. **Iterative discussion** - Continuously engage with the user to improve the plan through multiple rounds of feedback

### Discussion Guidelines

- **Ask proactively**: Actively confirm with the user on parts that are unclear or potentially ambiguous
- **Provide options**: When multiple implementation approaches exist, list pros and cons for the user to choose
- **Show drafts early**: Share partial plan drafts to get feedback before completing the full plan
- **Verify understanding**: Summarize current understanding at key decision points
- **Welcome changes**: Be open to revising the plan based on user feedback at any point

### Iterative Refinement Loop

```
1. Draft/Update plan section
2. Present to user for review
3. Gather feedback and questions
4. Incorporate feedback
5. Repeat until user confirms satisfaction
```

### Plan Refinement Checklist

Before considering the plan complete, confirm the following:

- [ ] **Each task has a clear Goal** describing the outcome (not the steps)
- [ ] All file paths for tasks are clearly specified
- [ ] Code detail level matches task type (see Code Detail Guidelines)
- [ ] Test cases cover main scenarios
- [ ] User has no questions about the architecture approach
- [ ] Edge cases and error handling have been considered
- [ ] Task dependencies and execution order are clear
- [ ] Total task count is specified in header
- [ ] Each task has a verification step
- [ ] All task headings use checkbox format: `### [ ] Task N: [Name]`
- [ ] Tasks are separated by `---`

### Plan Completion Output

When the plan refinement is complete, output:

**"Plan has been refined and saved to `plans/<filename>.md`. Total: [N] tasks in sequential order.**

**When you're ready to execute, use the `executing-plans` skill in Agent mode. The executor will follow tasks sequentially."**

**Do not proactively start execution.** Let the user decide when to proceed.

## Handoff to Execution

The plan produced by this skill is designed to be consumed by the `executing-plans` skill:

- **Checkbox tracking**: Each task has `[ ]` that will be marked `[x]` when completed
- **Sequential execution**: Tasks are numbered and executed in order
- **Batch checkpoints**: Executor will pause for review every few tasks
- **Clear verification**: Each task has defined completion criteria
- **Resumable**: Progress is tracked in the plan file itself via checkboxes

Ensure the plan format follows the structure above for smooth execution handoff.
