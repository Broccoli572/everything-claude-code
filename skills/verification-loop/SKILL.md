---
name: verification-loop
description: Verify a significant change or PR against actual repository gates and report failures, skipped checks and residual risk.
origin: ECC
---

# Verification Loop Skill

Check the current project scripts and CI before selecting commands.

## When to Use

Invoke this skill:
- After completing a feature or significant code change
- Before creating a PR
- When you want to ensure quality gates pass
- After refactoring

## Verification phases

1. Identify the actual task diff and base. Include staged, unstaged and relevant new files. For PRs compare to the target branch merge base.
2. Start with a focused regression check. Resolve build, type, lint, test and coverage commands from the project. Keep required thresholds and all mandatory gates.
3. Run each check directly. Preserve its exit status before summarizing output. When checks fail, retain the first actionable error, redact sensitive content and report blocked checks.
4. Use project security checks. Report paths and redacted findings only. Review the diff for unrelated edits, error handling and edge cases.
5. Report what actually ran. Missing checks, skipped tests and unavailable coverage are not successful results.

## Output format

For each applicable gate record PASS, FAIL, BLOCKED, or NOT RUN with supporting evidence. Mark inapplicable checks separately with a reason. Include coverage if measured and any remaining risks.

## Revalidation

Recheck affected behavior after a meaningful change. Before delivery verify every required gate, reusing results only when all relevant inputs are unchanged and policy allows it.
