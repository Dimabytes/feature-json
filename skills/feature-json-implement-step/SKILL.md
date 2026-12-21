---
name: feature-json-implement-step
description: Implements a specific step from feature.json. Requires the exact step id; an execution plan is optional. Reads the feature spec and progress log, plans the step itself when no plan is given, then implements, tests, commits, and logs progress. This skill must only be invoked manually by the user — never auto-triggered by other skills or agents.
---

## Your Task

If `.feature-json.config.json` exists in the repo root, follow every line in `implement.instructions`.

Task folder `tasks/<slug>/`: the slug you were given.

1. Read `tasks/<slug>/feature.json` (including relatedSources) and `tasks/<slug>/progress.txt`
2. Pick step(s) specified by user. Work only on those steps.
3. If you got a plan, follow it. Otherwise plan the step yourself before writing code: read the code it touches and the `relatedSources` it needs, think through edge cases and tradeoffs, and pick the checks from its `changes`. Keep this plan in your context, not in a file.
   A step with `reviewOf` (id `REVIEW-…`) is a group review step. You get the review findings instead of a plan: fix them in the code of the steps it lists, by the rules in [Review findings](#review-findings).
4. Implement those steps.
5. Run the project's appropriate type check and linter check commands.
6. Update `feature.json` to set `passes: true` for the completed step. Skip this when an orchestrator runs you (see below).
7. Append your progress to `tasks/<slug>/progress.txt`
8. Commit the changes. When the project has no convention, use message: `feat: [step ID] - [step Title]`.

Progress Report Format
APPEND to progress.txt (never replace, always append, create file if missing):
This progress will be used by future agents to understand where things stand

## [Date/Time] - [step ID]

- What was implemented
- **Learnings for future iterations:**
  - Patterns discovered (e.g., "this codebase uses X for Y")
  - Gotchas encountered (e.g., "don't forget to update Z when changing W")
  - Useful context (e.g., "the evaluation panel is in component X")

---

Keep is short. Small sentences. Bullet points.

## Important

- Do NOT commit broken code
- Keep changes focused and minimal
- Follow existing code patterns
- By default use the current feature branch.

## If you are running as subagent

When an orchestrator runs you:

- Do not set `passes`. The orchestrator sets it after review, Fix and the long checks.
- Before you report, run only the quick checks: lint, typecheck, unit tests.
- Do not start a check that takes more than about 15 minutes (a full replay, a backtest, a full parity gate), even when the step lists it. The orchestrator asks for it after the review.

## Review findings

You decide what to fix. This holds when the parent resumes you with review findings, and for the findings of a group review step.

- Fix every real bug and every real problem: something that can happen in real use, or that breaks what the step must do. Do not skip one because its fix is long.
- Reject a finding about a case that will not happen in practice. Much code for such a case is over-engineering: it makes the feature worse, not safer.
- Reject a finding that changes what the feature does or moves its focus. `feature.json` sets the scope, not the reviewer.
- Judge the finding, not its label. A reviewer can be wrong: a `nit` can be a real bug, and a "bug" can be a nit.
- Name each rejected finding and its reason in one line in your report.
