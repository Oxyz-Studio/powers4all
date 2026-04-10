# Planner / Generator / Evaluator — Implementation Plan

> **For agentic workers:** Use `pa:implement` to execute this plan feature-by-feature. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Restructure Powers4All skills to follow the Planner/Generator/Evaluator pattern — simplify planning, add graded evaluation, remove dead weight.

**Architecture:** Replace 5 inherited skills with 2 new ones (`implement`, `evaluate`). Modify `writing-plans` to produce PRD-level plans. Graft the evaluate call onto `investigate` and `preview` when they produce code. Update all references.

**Tech Stack:** Markdown skill files, no code dependencies.

---

## File Structure

### Create
- `skills/implement/SKILL.md` — Generator skill
- `skills/evaluate/SKILL.md` — Evaluator skill

### Modify
- `skills/writing-plans/SKILL.md` — Simplify to PRD-level planning
- `skills/investigate/SKILL.md` — Add evaluate call after fix
- `skills/preview/SKILL.md` — Add evaluate call after style application
- `skills/start/SKILL.md` — Update references to new skills
- `skills/using-pa/SKILL.md` — Update skills table
- `CLAUDE.md` — Update skills table

### Delete
- `skills/executing-plans/` — Absorbed by `implement`
- `skills/subagent-driven-development/` — Absorbed by `implement`
- `skills/dispatching-parallel-agents/` — Absorbed by `implement`
- `skills/requesting-code-review/` — Absorbed by `evaluate`
- `skills/verification-before-completion/` — Absorbed by `evaluate`

---

### Task 1: Create the `evaluate` skill

**Files:**
- Create: `skills/evaluate/SKILL.md`

- [ ] **Step 1: Write the evaluate skill**

Write `skills/evaluate/SKILL.md` with the following content:

```markdown
---
name: evaluate
description: "Evaluator — separate agent that scores implementation against graded rubrics. Never the same agent as the one that implemented. Use after any workflow that produces code."
---

# The Iron Law

NO SELF-EVALUATION. The Evaluator is ALWAYS a separate agent from the Generator.

An agent that codes AND evaluates its own code will always praise its work, even when quality is subpar. Separation is mandatory.

# When to Use

Call this skill after any workflow produces code:
- `investigate` with fix approved → rubric "bug fix"
- `preview` with style applied → rubric "style"
- `implement` after each feature → rubric "feature"

# How It Works

1. The calling skill dispatches a **fresh subagent** with the Evaluator role
2. The Evaluator reads the plan/spec AND the implementation
3. The Evaluator scores against the relevant rubric (1-10 per criterion)
4. If average score < 8/10 → structured feedback sent back to the Generator for iteration
5. If average score >= 8/10 → validated, summary pushed to the browser

# Dispatching the Evaluator

Use the Agent tool to dispatch a subagent with this prompt template:

"""
You are an Evaluator. Your job is to score this implementation against explicit criteria.

CRITICAL: Approach the code assuming bugs exist. Do not trust the implementer's report — verify everything independently.

## What was requested
[Paste the spec/plan/diagnosis that defined what needed to be built or fixed]

## What was implemented
[Paste a summary of what was done, or provide git diff SHAs]

## Rubric
[Paste the relevant rubric from below]

## Your task
1. Read the actual code changes (git diff or read modified files)
2. Score each criterion 1-10 with a one-line justification
3. Compute the average score
4. If average < 8: list specific issues with file references and how to fix them
5. If average >= 8: confirm validation with a brief summary of strengths

## Output format
Criterion: [name] — [score]/10 — [one-line justification]
...
Average: [X]/10
Decision: VALIDATED | NEEDS_ITERATION
Feedback: [specific issues to fix, or strengths summary]
"""

# Rubrics

## Feature Rubric (evolutions)

| Criterion | What to evaluate |
|---|---|
| Functional fit | Does the implementation match the user stories and acceptance criteria from the PRD? |
| Code quality | Is the code clean, readable, and maintainable? No dead code, no unnecessary complexity? |
| UX coherence | Is the user experience consistent with the rest of the application? No jarring transitions or broken flows? |
| Robustness | Are edge cases handled? Does the feature degrade gracefully? No silent failures? |

## Bug Fix Rubric (investigate)

| Criterion | What to evaluate |
|---|---|
| Effective correction | Does the fix address the root cause (not just the symptom)? Does the original bug scenario now work correctly? |
| Non-regression | Are existing features unaffected? Do all tests still pass? |
| Defense in depth | Are safeguards added at multiple layers to prevent recurrence? |
| Case coverage | Does the fix handle related edge cases (boundary values, empty inputs, concurrent access)? |

## Style Rubric (preview)

| Criterion | What to evaluate |
|---|---|
| Preview fidelity | Do the applied changes match exactly what was shown in the approved preview? |
| Visual coherence | Is the change consistent with the overall design language of the application? |
| No side effects | Are other elements unaffected? No broken layouts, no style leaks? |

# Iteration Loop

When the Evaluator returns NEEDS_ITERATION:

1. Read the feedback
2. The Generator (or the calling skill) fixes the specific issues listed
3. Re-dispatch the Evaluator with the same rubric
4. Repeat until VALIDATED or 3 iterations (after 3: escalate to the user)

# Browser Output

After validation, push a summary to the browser in business language:

## For VALIDATED (score >= 8/10):
Show a "Quality verified" section with:
- Overall assessment (one sentence in business language)
- Key strengths (2-3 bullet points in business language)
- Average score displayed as a simple quality indicator

## For NEEDS_ITERATION:
No browser output — iteration happens silently. The user sees the final result only after validation.

## For escalation (3+ failed iterations):
Push a page explaining that the implementation needs human review, with a plain-language summary of what the Evaluator found.
```

- [ ] **Step 2: Commit**

```bash
git add skills/evaluate/SKILL.md
git commit -m "feat: add evaluate skill (Evaluator with graded rubrics)"
```

---

### Task 2: Create the `implement` skill

**Files:**
- Create: `skills/implement/SKILL.md`

- [ ] **Step 1: Write the implement skill**

Write `skills/implement/SKILL.md` with the following content:

```markdown
---
name: implement
description: "Generator — implements features from a PRD, finds its own technical path, iterates on Evaluator feedback. Use after writing-plans produces a PRD."
---

# The Generator

You receive a PRD (Product Requirements Document) with user stories and acceptance criteria. Your job is to implement it feature by feature.

# Principles

1. **Find your own path.** The PRD tells you WHAT to build, not HOW. You decide the technical approach.
2. **Feature by feature.** Implement one feature at a time, commit after each, then hand off to the Evaluator.
3. **Use subagents when useful.** If you have genuinely independent features that can be built in parallel, dispatch subagents. But don't use subagents by default — direct implementation is simpler.
4. **Iterate on feedback.** When the Evaluator returns issues, fix them and re-submit. Don't argue — fix.
5. **Push progress to the browser.** The user sees their request progressing through visual updates.

# Workflow

## Step 1: Read and understand the PRD

Read the PRD from the plan file. Identify:
- How many features / deliverables are there?
- What are the acceptance criteria for each?
- Are there dependencies between features, or can some be parallelized?

## Step 2: Implement feature by feature

For each feature:

1. **Implement** — Write the code. Follow existing patterns in the codebase. Keep changes focused.
2. **Self-check** — Before handing off to the Evaluator, do a quick sanity check:
   - Does it work? (Run relevant tests or manual verification)
   - Does it match the acceptance criteria?
   - Did you introduce any obvious regressions?
3. **Commit** — `git add` the relevant files and commit with a descriptive message.
4. **Hand off to Evaluator** — Invoke the `evaluate` skill with the relevant rubric.
5. **Iterate** — If the Evaluator returns NEEDS_ITERATION, fix the issues, commit, and re-submit.

## Step 3: Push progress to the browser

Update the browser after each feature is completed and validated:

```html
<h2>Implementation in progress</h2>
<p class="subtitle">Building what we agreed on</p>

<div class="progress-tracker">
  <div class="progress-step completed">Design review</div>
  <div class="progress-step completed">Your approval</div>
  <div class="progress-step active">Implementation</div>
  <div class="progress-step pending">Done</div>
</div>

<div class="section">
  <h3>Progress</h3>
  <ul style="margin-left: 1.25rem; color: var(--text-secondary); font-size: 0.9rem;">
    <li style="color: var(--success);">[Completed feature — in business terms] — Quality verified</li>
    <li style="color: var(--accent); font-weight: 500;">[Currently working on — in business terms]</li>
    <li style="color: var(--text-tertiary);">[Upcoming feature — in business terms]</li>
  </ul>
</div>

<p style="color: var(--text-secondary); margin-top: 1.5rem; font-size: 0.85rem;">
  This may take a moment. I will update this page as each step completes.
</p>
```

## Step 4: Final summary

After all features are implemented and validated, push the completion page (the `start` skill handles this).

# When to Use Subagents

Dispatch parallel subagents ONLY when:
- 2+ features have zero dependencies between them
- Each feature touches different files/modules
- The features can be tested independently

When dispatching subagents:
- Give each subagent the full context (PRD excerpt + codebase orientation)
- Each subagent implements, commits, then you dispatch the Evaluator for their work
- Review results for conflicts before proceeding

# Output Rules

ALL browser output follows the Powers4All communication rules:
- No file names, paths, line numbers, or code
- Business language only (modules, screens, features, behaviors)
- Progress shown as a visual tracker in the browser
```

- [ ] **Step 2: Commit**

```bash
git add skills/implement/SKILL.md
git commit -m "feat: add implement skill (Generator — feature-by-feature implementation)"
```

---

### Task 3: Simplify `writing-plans` to PRD-level planning

**Files:**
- Modify: `skills/writing-plans/SKILL.md`

- [ ] **Step 1: Rewrite the skill**

Replace the entire content of `skills/writing-plans/SKILL.md` with:

```markdown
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

```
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
```

- [ ] **Step 2: Delete the plan-document-reviewer-prompt**

```bash
rm skills/writing-plans/plan-document-reviewer-prompt.md
```

- [ ] **Step 3: Commit**

```bash
git add skills/writing-plans/SKILL.md
git add -u skills/writing-plans/
git commit -m "refactor: simplify writing-plans to PRD-level planning (Planner role)"
```

---

### Task 4: Add evaluate call to `investigate`

**Files:**
- Modify: `skills/investigate/SKILL.md`

- [ ] **Step 1: Replace STEP 7 (Verification Before Completion)**

In `skills/investigate/SKILL.md`, replace the entire STEP 7 section (from `# STEP 7 — Verification Before Completion` to the end of the completion HTML template, just before `# Red Flags`) with:

```markdown
# STEP 7 — Evaluation

After implementing the fix, invoke the `evaluate` skill with the **Bug Fix Rubric**.

Provide the Evaluator with:
- The diagnosis (root cause, what should happen vs. what happened)
- The defense-in-depth strategy (which layers were reinforced)
- The git commit(s) containing the fix

The Evaluator will score: effective correction, non-regression, defense in depth, case coverage.

If NEEDS_ITERATION: fix the issues flagged by the Evaluator, then re-submit. Do not push the completion page until VALIDATED.

Once VALIDATED, push the completion page to `$screen_dir/complete.html`:
```

Keep the existing completion HTML template that follows (the `<h2>Fix applied and verified</h2>` block). Then add after the HTML template:

```markdown
The Evaluator's quality summary (in business language) should be included in the "Verification" section of the completion page.
```

- [ ] **Step 2: Remove the inline IRON-LAW verification block**

Remove the `<IRON-LAW>` block and the 4-point verification checklist that was in STEP 7 (these are now handled by the Evaluator).

- [ ] **Step 3: Commit**

```bash
git add skills/investigate/SKILL.md
git commit -m "refactor: investigate delegates post-fix verification to evaluate skill"
```

---

### Task 5: Add evaluate call to `preview`

**Files:**
- Modify: `skills/preview/SKILL.md`

- [ ] **Step 1: Replace STEP 5 (Verification Before Completion)**

In `skills/preview/SKILL.md`, replace the entire STEP 5 section (from `# STEP 5 — Verification Before Completion` through the completion HTML template) with:

```markdown
# STEP 5 — Evaluation

After applying the style change, invoke the `evaluate` skill with the **Style Rubric**.

Provide the Evaluator with:
- The approved preview (what the user selected)
- The actual CSS/style changes made
- The git commit(s) containing the change

The Evaluator will score: preview fidelity, visual coherence, no side effects.

If NEEDS_ITERATION: fix the issues, then re-submit. Do not push the completion page until VALIDATED.

Once VALIDATED, push the completion page to `$screen_dir/complete.html`:
```

Keep the existing completion HTML template (the `<h2>Change applied</h2>` block). Then add after the HTML template:

```markdown
The Evaluator's quality summary (in business language) should be included in the "What was checked" section of the completion page.
```

- [ ] **Step 2: Remove the inline IRON-LAW verification block and the 5-point checklist**

Remove the `<IRON-LAW>` block and the detailed verification steps from STEP 5 (now handled by the Evaluator). Also remove the intermediate "verifying" progress page (the Evaluator handles this loop internally).

- [ ] **Step 3: Commit**

```bash
git add skills/preview/SKILL.md
git commit -m "refactor: preview delegates post-apply verification to evaluate skill"
```

---

### Task 6: Update `start` skill references

**Files:**
- Modify: `skills/start/SKILL.md`

- [ ] **Step 1: Update Phase 4 implementation handoff**

In `skills/start/SKILL.md`, find the line in Phase 4 (STEP 4D):

```
If **go**: Invoke the `writing-plans` skill to create the implementation plan. After the plan is written, invoke `subagent-driven-development` or `executing-plans` depending on user choice. Push progress updates to the browser during implementation.
```

Replace with:

```
If **go**: Invoke the `writing-plans` skill to create the PRD. After the PRD is written, invoke the `implement` skill. The implement skill handles feature-by-feature implementation with quality evaluation after each feature. Push progress updates to the browser during implementation.
```

- [ ] **Step 2: Commit**

```bash
git add skills/start/SKILL.md
git commit -m "refactor: start skill references implement instead of old execution skills"
```

---

### Task 7: Update `using-pa` skills table

**Files:**
- Modify: `skills/using-pa/SKILL.md`

- [ ] **Step 1: Replace the skills table**

In `skills/using-pa/SKILL.md`, replace the `### Available Skills` section with:

```markdown
### Available Skills

| Skill | When to use |
|---|---|
| `start` | Any new request from the user — bug, question, style change, feature |
| `investigate` | Bug investigation and diagnosis |
| `explain` | Answering functional questions about the application |
| `preview` | Previewing style or visual changes |
| `writing-plans` | Creating a PRD (Product Requirements Document) after design approval |
| `implement` | Feature-by-feature implementation from a PRD |
| `evaluate` | Quality evaluation with graded rubrics (separate agent, never self-review) |
```

- [ ] **Step 2: Commit**

```bash
git add skills/using-pa/SKILL.md
git commit -m "refactor: update using-pa skills table for Planner/Generator/Evaluator"
```

---

### Task 8: Update `CLAUDE.md` skills table

**Files:**
- Modify: `CLAUDE.md`

- [ ] **Step 1: Replace the skills table**

In `CLAUDE.md`, replace the `### Skills` section with:

```markdown
### Skills

| Skill | Purpose |
|---|---|
| `start` | Entry point — classifies request, launches browser, orchestrates |
| `investigate` | Bug diagnosis in business language |
| `explain` | Answer functional questions with visual explanations |
| `preview` | Preview style/visual changes before/after |
| `writing-plans` | Planner — produces PRD with user stories and acceptance criteria |
| `implement` | Generator — feature-by-feature implementation from PRD |
| `evaluate` | Evaluator — separate agent, graded rubrics, quality feedback loop |
```

- [ ] **Step 2: Commit**

```bash
git add CLAUDE.md
git commit -m "refactor: update CLAUDE.md skills table for Planner/Generator/Evaluator"
```

---

### Task 9: Delete obsolete skills

**Files:**
- Delete: `skills/executing-plans/`
- Delete: `skills/subagent-driven-development/`
- Delete: `skills/dispatching-parallel-agents/`
- Delete: `skills/requesting-code-review/`
- Delete: `skills/verification-before-completion/`

- [ ] **Step 1: Remove the 5 obsolete skill directories**

```bash
rm -rf skills/executing-plans/
rm -rf skills/subagent-driven-development/
rm -rf skills/dispatching-parallel-agents/
rm -rf skills/requesting-code-review/
rm -rf skills/verification-before-completion/
```

- [ ] **Step 2: Commit**

```bash
git add -u skills/
git commit -m "refactor: remove 5 obsolete skills (absorbed by implement + evaluate)"
```
