# Choosing step `effort`

Effort controls how many resources the model spends on a step — not what it knows. The model sets capability; effort sets how much reading, thinking, tool calls, turns, and self-verification the model puts into the step.

## Scale

Five levels: `low`, `medium`, `high`, `xhigh`, `max`.

- **Default (omit `"effort"`):** uses the role's configured effort in `.feature-json.config.json` / `.herdr-fleet.config.json`. **Leave `"effort"` unset on most steps.**
- **`low` / `medium`:** narrow, mechanical, well-specified changes that are fast to verify in one pass (small schema/config edit, isolated helper, straightforward rename, procedural runbook step with clear commands).
- **`high`:** standard multi-file engineering steps with real logic, invariants, and tests.
- **`xhigh`:** complex steps with many moving parts, subtle contracts/state/cache-key interactions, or work that is hard to verify quickly by hand and benefits from extra self-verification.
- **`max`:** use rarely — only for genuinely deep debugging or architecture-level work where stopping early is expensive.

## Mismatch signals

- **Too low** shows up in a single run: the agent stops early, leaves edge cases or failing tests unfinished, and needs follow-up nudges.
- **Too high** shows up as a pattern: slow runs, unnecessary tokens, over-engineering, or unsolicited refactoring outside the step's `changes`.

## Rules of thumb

1. **Omit `"effort"` by default.** Set it only on steps that clearly stand out as simpler (`low`/`medium`) or riskier (`xhigh`) than the project default.
2. **Adjust effort before swapping models.** If an agent knew the domain but stopped short or over-worked, adjust effort. Change the model only when higher effort still fails due to capability.
3. **Reset to default when switching to a stronger model.** Level names match across models, but each model calibrates its own dial — a stronger model often finishes the same step one stop lower.
4. **Never set `"effort"` on a `manual` step.**
