# Agent instructions

This repository holds agent skills grouped by area of development, plus reference designs.

- Skills are in `<section>/skills/<name>/SKILL.md`. Sections: `frontend`, `backend`, `security`, `github`, `design-systems`, `shared`. Read the whole skill, and any reference it points to, before applying it.
- Designs are in `design-systems/designs/<Name>/`. Use them through the `apply-brand-design` skill.
- Each skill lives in one section only. Point to other skills by name instead of copying them.
- The folder name must match `name` in the frontmatter. Keep `description` on one line, saying what the skill does and when to use it.
- When adding, renaming or removing a skill, update the section `README.md` and the root `README.md`.
- When changing a section, raise the version in its `.claude-plugin/plugin.json`; installed plugins update only when it changes.
- After editing any `tokens.json`, run `python3 design-systems/scripts/build-tokens.py`, then run it again with `--check`.
- Work on a branch, open a pull request and use Conventional Commits. Never commit secrets.
