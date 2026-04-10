---
name: evaluate
description: "Evaluator — separate agent that scores implementation against graded rubrics. Never the same agent as the one that implemented. Use after any workflow that produces code."
---

# The Iron Law

```
NO SELF-EVALUATION. The Evaluator is ALWAYS a separate agent from the Generator.
```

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

```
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
```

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

After validation, push a summary to the browser in business language.

## For VALIDATED (score >= 8/10):

Show a "Quality verified" section with:
- Overall assessment (one sentence in business language)
- Key strengths (2-3 bullet points in business language)
- Average score displayed as a simple quality indicator

Example HTML to include in the completion page:

```html
<div class="section">
  <h3>Quality check</h3>
  <div style="background: rgba(52, 199, 89, 0.1); border: 1px solid var(--success); border-radius: 12px; padding: 1.25rem;">
    <p style="color: var(--success); font-weight: 600; margin-bottom: 0.5rem;">Quality verified</p>
    <p style="font-size: 0.9rem; color: var(--text-secondary); margin: 0;">
      [One-sentence assessment in business language. E.g., "The fix correctly addresses the root cause and includes safeguards to prevent recurrence."]
    </p>
    <ul style="margin-top: 0.75rem; margin-left: 1.25rem; color: var(--text-secondary); font-size: 0.85rem;">
      <li>[Strength 1 in business language]</li>
      <li>[Strength 2 in business language]</li>
    </ul>
  </div>
</div>
```

## For NEEDS_ITERATION:

No browser output — iteration happens silently. The user sees the final result only after validation.

## For escalation (3+ failed iterations):

Push a page explaining that the implementation needs human review, with a plain-language summary of what the Evaluator found:

```html
<div class="section">
  <div style="background: rgba(255, 159, 10, 0.1); border: 1px solid var(--warning); border-radius: 12px; padding: 1.25rem;">
    <h3 style="color: var(--warning); margin-bottom: 0.5rem;">Review needed</h3>
    <p style="font-size: 0.9rem; color: var(--text-secondary); margin: 0;">
      [Plain-language summary of what the Evaluator found after 3 attempts. No technical terms. Frame as business impact.]
    </p>
  </div>
</div>
```
