# squad-skills

Personal Squad skills marketplace for jb-apei.

## Usage

Skills are automatically discovered when adding team members in Squad sessions.
Each skill lives in `skills/{name}/SKILL.md`.

Point your `marketplaces.json` at this repo:

`json
{
  "name": "jb-apei",
  "url": "https://github.com/jb-apei/squad-skills/tree/main/skills",
  "type": "github",
  "owner": "jb-apei",
  "repo": "squad-skills",
  "path": "skills",
  "branch": "main",
  "primary": true
}
`

## Skills

| Name | Domain | Confidence | Description |
|------|--------|------------|-------------|
| `agent-collaboration` | team-workflow | high | Standard collaboration patterns for all squad agents — worktree awaren... |
| `agent-conduct` | team-governance | high | Shared hard rules enforced across all squad agents |
| `architectural-proposals` | architecture, product-direction | high | How to write comprehensive architectural proposals that drive alignmen... |
| `ci-validation-gates` | ci-cd | high | Defensive CI/CD patterns: semver validation, token checks, retry logic... |
| `cli-wiring` | general | medium | Squad skill |
| `client-compatibility` | orchestration | high | Platform detection and adaptive spawning for CLI vs VS Code vs other s... |
| `cross-machine-coordination` | general | medium | Squad skill |
| `cross-squad` | orchestration | medium | Coordinating work across multiple Squad instances |
| `distributed-mesh` | distributed-coordination | high | How to coordinate with squads on different machines using git as trans... |
| `docs-standards` | documentation | high | Microsoft Style Guide + Squad-specific documentation patterns |
| `economy-mode` | model-selection | low | Shifts Layer 3 model selection to cost-optimized alternatives when eco... |
| `error-recovery` | reliability, agent-coordination | high | Standard recovery patterns for all squad agents. When something fails,... |
| `external-comms` | community, communication, workflow | low | PAO workflow for scanning, drafting, and presenting community response... |
| `gh-auth-isolation` | security, github-integration, authentication, multi-account | high | Safely manage multiple GitHub identities (EMU + personal) in agent wor... |
| `git-workflow` | version-control | high | Squad branching model: dev-first workflow with insiders preview channe... |
| `github-multi-account` | general | high | Detect and set up account-locked gh aliases for multi-account GitHub. ... |
| `history-hygiene` | documentation, team-collaboration | high | Record final outcomes to history.md, not intermediate requests or reve... |
| `humanizer` | communication, tone, community | low | Tone enforcement patterns for external-facing community responses |
| `init-mode` | orchestration | high | Team initialization flow (Phase 1 proposal + Phase 2 creation) |
| `iterative-retrieval` | agent-coordination | high | Max-3-cycle protocol for agent sub-tasks with WHY context and coordina... |
| `model-selection` | general | medium | Squad skill |
| `nap` | general | medium | Squad skill |
| `notification-routing` | communication | high | Route agent notifications to specific channels by type — prevent alert... |
| `personal-squad` | general | medium | Squad skill |
| `pr-review-response` | pull-requests, code-review, traceability | low | Teaches agents to reply to PR review comment threads after fixing issu... |
| `pr-screenshots` | pull-requests, visual-review, docs, testing | high | Capture Playwright screenshots and embed them in GitHub PR description... |
| `project-conventions` | project-conventions | medium | Core conventions and patterns for this codebase |
| `ralph-two-pass-scan` | general | medium | Squad skill |
| `reflect` | team-memory, learning | high | Learning capture system that extracts HIGH/MED/LOW confidence patterns... |
| `release-process` | general | medium | Squad skill |
| `reskill` | team-optimization | high | Team-wide charter and history optimization through skill extraction |
| `retro-enforcement` | general | medium | Squad skill |
| `reviewer-protocol` | orchestration | high | Reviewer rejection workflow and strict lockout semantics |
| `secret-handling` | security, file-operations, team-collaboration | high | Never read .env files or write secrets to .squad/ committed files |
| `session-recovery` | workflow-recovery | high | Find and resume interrupted Copilot CLI sessions using session_store q... |
| `squad-conventions` | project-conventions | high | Core conventions and patterns used in the Squad codebase |
| `test-discipline` | quality | high | Update tests when changing APIs — no exceptions |
| `tiered-memory` | memory-management, performance | high | Three-tier agent memory model (hot/cold/wiki) for 20-55% context reduc... |
| `versioning-policy` | release, versioning, npm, CI | medium | Semver versioning rules for Squad SDK and CLI — prevents prerelease ve... |
| `windows-compatibility` | platform | high | Cross-platform path handling and command patterns |
