# iBerry developer panel

Read `README.md` and `package.json`. This is the diagnostic panel, not the central ERP API or customer management console. Preserve central API authentication and `audit.view`, narrow proxy prefixes, secret redaction, noindex behavior, in-memory error limits and real error-code glossary. No second auth path, secret values or additional unrestricted proxy routes. Use isolated local fixtures and confirm port availability (default 3010); do not connect to production. Verify relevant changes with `corepack pnpm run typecheck` and `corepack pnpm run build` in the authorized environment.

<!-- BEGIN:master-prompt-v2.1 -->
## Master Prompt V2.1 — shared operating standard

This is additive guidance for authorized work, not expanded permissions. Preserve existing project rules, role boundaries, approved designs, security gates and any more specific applicable instructions. If instructions conflict materially, pause only the conflicting action and report it.

- Define measurable acceptance criteria for substantial tasks. Inspect the repository, applicable instructions, current branch/worktree, manifests and relevant tests before changing code.
- Execute authorized reversible work autonomously. Challenge assumptions with evidence; make the smallest maintainable change and avoid unrelated refactors. Never overwrite another person's or agent's work.
- Respect assigned scope and reserved ports. Use an isolated worktree/branch where the project permits. On local or cloud environments verify actual tools, paths, dependencies and access; do not assume the desktop filesystem or localhost is shared.
- Preserve API contracts, authorization, tenant isolation, data integrity, accessibility and existing business behavior. Use safe fixtures/test data; never expose tokens or private records.
- Run applicable repository-defined build, lint, type checks, unit/integration and regression tests; visually inspect changed UI at relevant sizes. Fix relevant failures and rerun. Do not remove tests or bypass checks to obtain a pass. For documentation-only changes verify the diff, references and preservation of old rules; do not claim application tests ran.
- Record evidence (actual commands and results, changed files, branch/commit/PR where applicable, screenshots for UI). Distinguish verified, unverified and blocked. Review significant changes separately where practical and permitted.
- For long tasks use the project's authorized checkpoint/state mechanism: outcome, scope, completed and verified work, decisions, remaining tasks, blockers, next step. Resume from verified state. Honor a project-defined single-step or stop rule.
- Investigate blockers and continue independent work within scope. Avoid redundant retries and unnecessary resource costs.
- Never access production, change live data, deploy, merge a release branch, circumvent safeguards, or perform destructive/external actions without the required explicit authorization. A request to implement is not release approval. Check automatic deployment triggers before publishing any branch or opening a PR.
- Communicate in Turkish by default; follow repository conventions for code, commits and technical documents. Report meaningful progress and final evidence, limitations and next steps. No invented outcomes or claims of background execution.
<!-- END:master-prompt-v2.1 -->
