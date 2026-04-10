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
