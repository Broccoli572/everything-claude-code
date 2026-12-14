# Everything Claude Code (ECC) — Agent Instructions

Use the checked-out package.json for the version and the installed role and skill metadata for availability. Keep repository conventions local.

## Scope and planning

- Start with the task, affected files and acceptance criteria. Plan dependencies and risks for complex changes. Handle focused changes directly.
- Delegate independent work only where available, authorized and useful. Check role capabilities and avoid overlapping writes. If a role is missing, do the check locally and flag any mandatory independent review still outstanding.
- Follow existing API and storage contracts. For new services, evaluate templates for license, security and fit before adoption.
- At handoff or under context pressure, summarize decisions, affected paths, remaining failures and next checks. Diagnose the first actionable failure and verify its fix before repeating broader checks.

## Security before every commit

- Never hardcode credentials. Use a secret manager or environment variables and validate required secrets at startup.
- Validate all external inputs at boundaries using schemas. Parameterize SQL, prevent XSS, protect against CSRF, verify authentication and authorization, and rate-limit endpoints. Document any inapplicable checks.
- Handle errors explicitly at every level. Give users actionable messages and keep sensitive details out of errors and logs.
- Stop affected operations on a security incident. Redact evidence, arrange review, fix critical findings and check for related exposure. Promptly rotate compromised credentials under authorized incident procedures or immediately alert the responsible owner.

## Implementation and testing

- Use immutable updates and return new objects. Keep files focused by domain, usually 200–400 lines and under 800. Use clear names, functions under 50 lines and at most four levels of nesting. Avoid hardcoded values.
- TDD is mandatory for code changes. Write a failing test for the intended reason, implement the minimal fix, then refactor with tests passing. Check isolation and mocks before changing a failing test.
- Require unit, integration and critical-flow E2E tests and a minimum of 80% coverage. Run focused checks first and complete all mandatory checks before delivery. Follow the repository's actual scripts and CI requirements.
- Review the full task diff for security, performance, maintainability and acceptance criteria. Resolve CRITICAL/HIGH issues. Report commands, observed results, skips, blocked checks and residual risk. Include a reproducible verification case.

## Knowledge and Git

- Record team decisions, API changes and runbooks once in existing project docs. Ask before creating a new top-level file if no location is clear. Store personal preferences only through authorized memory facilities. Never persist secrets.
- Commit, push and open a PR only within the authorization for each action. Use Conventional Commits (`<type>: <description>`, with feat, fix, refactor, docs, test, chore, perf or ci). For a PR, summarize the full diff relative to the target branch and include a test plan.
