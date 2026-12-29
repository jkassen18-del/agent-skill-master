# Design systems

Building design systems, applying a reference design, and the 20 designs themselves.

| Skill | What it does |
|---|---|
| [build-design-system](skills/build-design-system/SKILL.md) | Create, extend or audit a design system - tokens (tiers, W3C format, theming, dark mode), accessible component APIs, stories per state, visual regression, versioning, deprecation and design-to-code handoff. |
| [apply-brand-design](skills/apply-brand-design/SKILL.md) | Style a page, app or prototype from one of the 20 bundled reference designs (AMD, Apple, Atlassian, Carbon, Claude, Cloudscape, GitHubPrimer, Google, Intel, Lightning, Linear, Liqid, Microsoft, NVIDIA, Nike, Notion, SteveScargall, Stripe, UberBase, Vercel), using their tokens and component CSS. |

## Designs

Open any `index.html` in a browser; there is no build step.

- [AMD](designs/AMD/index.html)
- [Apple](designs/Apple/index.html)
- [Atlassian](designs/Atlassian/index.html)
- [Carbon](designs/Carbon/index.html)
- [Claude](designs/Claude/index.html)
- [Cloudscape](designs/Cloudscape/index.html)
- [GitHubPrimer](designs/GitHubPrimer/index.html)
- [Google](designs/Google/index.html)
- [Intel](designs/Intel/index.html)
- [Lightning](designs/Lightning/index.html)
- [Linear](designs/Linear/index.html)
- [Liqid](designs/Liqid/index.html)
- [Microsoft](designs/Microsoft/index.html)
- [NVIDIA](designs/NVIDIA/index.html)
- [Nike](designs/Nike/index.html)
- [Notion](designs/Notion/index.html)
- [SteveScargall](designs/SteveScargall/index.html)
- [Stripe](designs/Stripe/index.html)
- [UberBase](designs/UberBase/index.html)
- [Vercel](designs/Vercel/index.html)

Six designs (Atlassian, Carbon, Cloudscape, GitHubPrimer, Lightning, UberBase) generate `tokens.css` from `tokens.json`. After editing the JSON run `python3 scripts/build-tokens.py`; add `--check` to test for stale files and low contrast.

These are reference recreations, not official or endorsed design systems. Brand names and trademarks belong to their owners.
