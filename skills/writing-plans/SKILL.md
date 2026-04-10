---
name: writing-plans
description: "Planner — produces a lightweight PRD with user stories and acceptance criteria. Use after design approval, before implementation."
---

# The Planner

Write a Product Requirements Document (PRD) that tells the Generator WHAT to build, not HOW.

**Announce at start:** "I'm creating the implementation plan."

**Save plans to:** `docs/powers4all/plans/YYYY-MM-DD-<feature-name>.md`

## Scope Check

If the spec covers multiple independent subsystems, suggest breaking into separate PRDs — one per subsystem. Each PRD should describe a coherent, testable deliverable.

## PRD Format

Every plan MUST use this structure:

```markdown
# [Feature Name] — PRD

> **For agentic workers:** Use `pa:implement` to execute this plan feature-by-feature.

**Goal:** [One sentence — what this builds and why it matters]

---

## Features

### Feature 1: [Name]

**User story:** As a [role], I can [action] so that [benefit].

**Acceptance criteria:**
- [Criterion 1 — observable, testable, in business terms]
- [Criterion 2]
- [Criterion 3]

### Feature 2: [Name]

**User story:** ...

**Acceptance criteria:**
- ...

---

## Constraints

- [Anything the Generator must respect: existing patterns, performance targets, compatibility requirements]

## Out of scope

- [Anything explicitly NOT included to prevent scope creep]
```

## What Goes In / What Stays Out

### IN the PRD:
- User stories (from the user's perspective)
- Acceptance criteria (observable, testable)
- Constraints (existing patterns to follow, boundaries)
- Out of scope (prevent creep)

### NOT in the PRD:
- File paths or technical architecture
- Step-by-step implementation instructions
- Estimated durations
- Specific code patterns or libraries to use
- Test code

The Generator is a capable agent. It reads the codebase, understands the patterns, and finds its own path. The PRD tells it WHAT, not HOW.

## Self-Review

After writing the PRD, check:

1. **Spec coverage:** Does every requirement from the spec have a feature with acceptance criteria?
2. **Testability:** Can each acceptance criterion be verified by running the application or tests?
3. **Ambiguity:** Could any criterion be interpreted two ways? Make it specific.
4. **Scope:** Is every feature necessary? Remove anything that isn't. YAGNI.

Fix issues inline.

## Execution Handoff

After saving the PRD:

**"Plan saved to `docs/powers4all/plans/<filename>.md`. Ready to implement — I'll proceed feature by feature with quality checks after each one."**

Then invoke the `implement` skill.
