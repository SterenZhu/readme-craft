<h1 align="center">readme-craft</h1>

<p align="center"><strong>Write, improve, and audit project READMEs</strong></p>

<p align="center">
  <a href="README.zh.md">中文</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="references/audit-rubric.md">Audit rubric</a>
</p>

<p align="center">
  <a href="SKILL.md"><img src="https://img.shields.io/badge/Agent_Skill-readme--craft-2563eb?style=flat" alt="Agent Skill: readme-craft"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-238636?style=flat" alt="License: MIT"></a>
</p>

readme-craft is an Agent Skill that checks source code, manifests, tests, and documentation before drafting a README. It helps readers understand the project, follow a verified setup path, and recognize the first successful result. Full drafts are bilingual by default, with a short badge row for verified project details and media where it helps explain the product.

## Quick start

If Codex has discovered the skill, open the project you want to document and ask:

```text
Use $readme-craft to write a README for this project.
```

To use a local copy of the skill, give Codex the path to its [SKILL.md](SKILL.md) and identify the project to document. You can also request a focused edit or an audit with prioritized findings.

## Project files

- [Skill instructions](SKILL.md) cover repository inspection, writing, and verification.
- [Audit rubric](references/audit-rubric.md) scores six categories across 24 criteria for a total of 100 points.
- [Visual guide](references/visual-design.md) covers opening layouts, language links, badges, and optional media.

## Credits

- The writing workflow, source verification, and audit rubric draw on good-readme. [Skill instructions](https://github.com/adewale/good-readme/blob/main/skills/good-readme/SKILL.md) · [Scoring rubric](https://github.com/adewale/good-readme/blob/main/skills/good-readme/references/quality-checklist.md)
- The opening layout and media guidance draw on write-awesome-readme. [README Patterns](https://github.com/0xCryptoZen/write-awesome-readme/blob/main/references/readme-patterns.md)

## License

[MIT](LICENSE)
