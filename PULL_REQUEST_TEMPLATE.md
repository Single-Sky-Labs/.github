<!-- Title must start with the Jira key, e.g. "SCRUM-24 Add repo rules" -->

## Jira
SCRUM-

## What and why
<!-- What changes, and why it is needed. Link the ADR if one applies. -->

## Test evidence
<!-- Commands you ran and their result, screenshots, or "n/a (docs only)". -->

## Checklist
- [ ] **Touches a red zone?** If ticked, the reviewer reads every line:
  - billing, ledger, metering
  - tenancy and customer isolation (incl. the SkyPilot AdminPolicy)
  - authentication, sessions, API keys
  - provider credentials and secrets handling
  - repo rules (`.github/`, `CODEOWNERS`, `.githooks/`, `.gitleaks.toml`)
- [ ] **Trivial:** docs, typos or comments only, no red zone. Self-merge allowed; review after merge.
- [ ] No secrets, `.env` files or keys are in this diff
