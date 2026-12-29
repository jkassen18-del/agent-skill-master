# GitHub

Commits, pull requests, Actions, repository governance, CI/CD and releases.

| Skill | What it does |
|---|---|
| [build-commits](skills/build-commits/SKILL.md) | Stage and write Git commits to standard (Conventional Commits incl. breaking changes, atomic hunks, verified identity and signing, secret scanning, autosquash on unpushed work). |
| [review-pull-request](skills/review-pull-request/SKILL.md) | Open, review and merge pull requests (branch naming, draft until green, Conventional Commit titles, body template, severity-labelled comments, CI triage, squash vs merge vs rebase, stacked PRs). |
| [ship-github-actions](skills/ship-github-actions/SKILL.md) | Author, harden and debug GitHub Actions workflows (least-privilege token, SHA-pinned actions, OIDC to clouds, script-injection safety, caching, matrices, concurrency, environments, reusable workflows). |
| [secure-repo-governance](skills/secure-repo-governance/SKILL.md) | Audit or set up GitHub repo and org governance with `gh api` - rulesets vs branch protection, required checks, reviews, CODEOWNERS, signed commits, tag rules, environments, secret and code scanning, Dependabot, vulnerability reporting, SECURITY.md, Actions permissions - as a gap table. |
| [ship-ci-cd](skills/ship-ci-cd/SKILL.md) | Design CI/CD pipelines on any platform (stages, build once and promote, environment gates, rolling/blue-green/canary/flags, expand-contract migrations, rollback vs roll-forward, monorepos, speed, OIDC). |
| [ship-readiness](skills/ship-readiness/SKILL.md) | Run an evidence-based go/no-go review (CI on the exact SHA, security, migrations, config, flags, observability, rehearsed rollback, on-call, approvals) with blocking vs non-blocking items and a verdict. |
| [ship-release](skills/ship-release/SKILL.md) | Version, tag, publish and promote releases (semver, changelogs, annotated tags, release-please/changesets/semantic-release, registries, hotfixes, rollback, yanking a bad version). |
