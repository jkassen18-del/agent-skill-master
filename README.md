# Agent Skill Master

31 Claude skills and 20 reference designs, one folder per area of development.

| Folder | Covers | Skills |
|---|---|---|
| [frontend](./frontend/) | UI code, UX and accessibility review, technical SEO. | `build-frontend`, `review-ui-ux`, `review-seo` |
| [backend](./backend/) | APIs, databases, architecture, infrastructure and running services. | `plan-architecture`, `build-backend`, `build-database`, `build-containers`, `build-iac`, `operate-observability`, `operate-incident` |
| [security](./security/) | Threat models, secure code review and supply-chain hardening. | `plan-threat-model`, `secure-code-review`, `secure-supply-chain` |
| [github](./github/) | Commits, pull requests, Actions, repository governance, CI/CD and releases. | `build-commits`, `review-pull-request`, `ship-github-actions`, `secure-repo-governance`, `ship-ci-cd`, `ship-readiness`, `ship-release` |
| [design-systems](./design-systems/) | Building design systems, applying a reference design, and the 20 designs themselves. | `build-design-system`, `apply-brand-design` |
| [shared](./shared/) | Skills every section uses: planning, testing, documentation, prompts and project setup. | `engineering-workflow`, `plan-codebase-analysis`, `build-project-setup`, `plan-test-strategy`, `test-validation`, `test-performance`, `core-documentation`, `core-prompt-engineering`, `core-token-efficiency` |

Each skill appears once. Skills point to each other by name, sometimes across folders, so install `shared` alongside any other section.

## Install in Claude Code

Each folder is also a plugin. Run inside Claude Code:

```text
/plugin marketplace add jkassen18-del/agent-skill-master
/plugin install frontend-skills@agent-skill-master
```

The plugins are `frontend-skills`, `backend-skills`, `security-skills`, `github-skills`, `design-systems-skills`, `shared-skills`.

Without plugins, copy individual skill folders into `.claude/skills/`. They must sit directly in that folder: Claude Code does not search section subfolders. `apply-brand-design` needs the `designs/` folder too, so install it as a plugin.

## Sources

- [jamal-gml/anthropica](https://github.com/jamal-gml/anthropica) at `38822fd` (MIT): every skill except the two below. The marketing skills `create-marketing-copy`, `create-seo-content` and `plan-campaign` are not included.
- [jkassen18-del/enterprise-design-systems](https://github.com/jkassen18-del/enterprise-design-systems) at `bfb8460` (MIT): the designs, the token script and `engineering-workflow`. Fourteen designs originate from [sscargal/ClaudeDesignSystems](https://github.com/sscargal/ClaudeDesignSystems).
- `apply-brand-design` is new.

Licence texts are in [LICENSES](./LICENSES/). Keep them with any copy.
