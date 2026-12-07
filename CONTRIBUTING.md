# Contributing a check

Add a folder under `checks/<check-name>/` with:

- `SKILL.md`: name and description in YAML frontmatter, scope, workflow, and report requirements.
- `prompt.md`: a copyable prompt with the target and approved scope left as placeholders.
- An example report, such as `examples/report.pdf` or `examples/report.md`: a synthetic example that models both a confirmed finding and an unknown.
- Optional references only when the check needs them.

Use primary sources for technical recommendations. Describe evidence, limits, and what would verify each recommended change. Keep checks read-only by default and do not add dependencies without a concrete need. Use invented examples only: no customer names, code, identifiers, secrets, or real report extracts. Test against a small fictitious case before proposing a check.
