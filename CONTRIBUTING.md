# Skill contribution guide

This repository grows as a collection of independently reusable PPT skills.

- Put each skill in `skills/<lowercase-hyphen-name>/SKILL.md`.
- Give every skill a concise frontmatter `name` and a description that says when it applies.
- Keep reusable instructions focused on one style or workflow. Preserve the presentation's subject and content priorities when applying a visual style.
- Add `agents/openai.yaml` for helpful UI metadata; keep automatic invocation enabled unless the skill explicitly needs a different mode.
- Add `references/`, `scripts/`, or `assets/` only when they provide resources the skill genuinely needs.
- When adding a skill, update `SKILLS.md` with its name, link, and one-line summary.
