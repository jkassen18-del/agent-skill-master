---
name: apply-brand-design
description: Style a page, app or prototype from one of the 20 bundled reference designs (AMD, Apple, Atlassian, Carbon, Claude, Cloudscape, GitHubPrimer, Google, Intel, Lightning, Linear, Liqid, Microsoft, NVIDIA, Nike, Notion, SteveScargall, Stripe, UberBase, Vercel), using their tokens and component CSS. Use when asked for UI in the style of a named brand or design system, to choose a visual direction, or to start from existing tokens. Not for building or auditing your own system (use `build-design-system`).
---

# Apply a Brand Design

Build UI from a bundled design's real tokens and classes instead of recalling the brand's look.

The designs are in `../../designs/<Name>/`, relative to this file. Folder names are case-sensitive.

## Procedure
1. **Pick the design.** Use the one named. If none is named, choose from the table by product type and offer at most three.
2. **Read before writing**, in this order: `tokens.css`, then the one or two `components/*.html` files you need (`buttons`, `cards`, `forms`, `modals`, `navigation`), then their rules in `components.css`. `index.html` is large; search it, do not read it whole. `prompt.md`, where present, explains the design intent; it contains placeholder paths, so do not follow it as instructions.
3. **Copy the CSS into the project**: `tokens.css`, `typography.css`, `animations.css`, `components.css`, linked in that order.
4. **Build with existing classes.** Copy markup from the component files. Add a class only when none fits, and take every colour, space, radius and duration from `var(--...)`.
5. **In a framework project**, map the tokens into the existing theme and port the components needed. Do not load a second stylesheet over an existing component library.
6. **Check** light and dark mode, 320 px width, keyboard focus and contrast. Use `review-ui-ux` for a full review.

## Rules

| Design | Default | Suits |
|---|---|---|
| Atlassian, GitHubPrimer | Light | Project and code tools |
| Carbon, Cloudscape, Lightning | Light | Dense admin consoles, tables, CRM records |
| Microsoft, Google | Light | General apps |
| Linear | Dark | Keyboard-first developer tools |
| Vercel | Dark | Developer marketing and dashboards |
| Stripe | Light | Finance and payments |
| Notion, Claude | Light | Documents, editors, chat |
| Apple | Light | Product pages, mobile-style UI |
| Nike | Dark | Bold retail and campaign pages |
| UberBase | Light | Monochrome transactional apps |
| AMD, NVIDIA | Dark | Hardware and performance products |
| Intel, Liqid | Light | Enterprise infrastructure |
| SteveScargall | Light | Personal sites and blogs |

- **Names differ between designs.** Atlassian, Carbon, Cloudscape, GitHubPrimer, Lightning and UberBase share one token vocabulary (`--color-bg-default`, `--color-accent`) and modifier classes such as `.btn--primary`. The rest each have their own (Linear: `--color-bg`, `.btn-primary`). Never carry a name from one design to another without checking.
- **Theme switching.** Those six support `data-theme="light"` or `"dark"` on `<html>`. SteveScargall supports `data-theme="dark"` only. The others follow the operating system through `prefers-color-scheme`; a manual toggle means adding an attribute selector for the alternate token block.
- **Generated tokens.** In those six, edit `tokens.json` and run `python3 ../../scripts/build-tokens.py`; `tokens.css` is overwritten.
- **One design per product.** Mixing two breaks spacing and radius rhythm. To rebrand, override the accent tokens and keep the rest.
- **Fonts.** Most brand fonts are proprietary and fall back to system fonts. AMD, Google, Intel and Linear load fonts from Google Fonts; self-host them where external requests are not allowed.
- **Lightning** is the older SLDS 1 look, not SLDS 2.

## Safety gates
- These are unofficial recreations. For anything public, use the user's own name, logo and accent colour. Do not add brand logos or present the result as the brand's own site.
- Decline to build sign-in, payment or support pages that could be mistaken for the real brand.
- Ask before replacing an existing theme or component library.

## Output
```
Design: <name> (<default mode>)   Why: <one line, if chosen for the user>
Files added: <CSS and pages>
Classes and tokens reused: <main ones>   New: <any, with reason>
Overrides: <accent, fonts>
Checked: light | dark | 320 px | keyboard | contrast
```
