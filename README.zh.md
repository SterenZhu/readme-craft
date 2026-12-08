<h1 align="center">readme-craft</h1>

<p align="center"><strong>编写、改版和审核项目 README</strong></p>

<p align="center">
  <a href="README.md">English</a> ·
  <a href="#快速上手">快速上手</a> ·
  <a href="references/audit-rubric.md">审计评分表</a>
</p>

<p align="center">
  <a href="SKILL.md"><img src="https://img.shields.io/badge/Agent_Skill-readme--craft-2563eb?style=flat" alt="Agent Skill：readme-craft"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-238636?style=flat" alt="许可证：MIT"></a>
</p>

readme-craft 是一个 Agent Skill。它从源码、包清单、测试和文档核对项目事实，帮助读者理解项目用途，按已经核对的步骤完成安装，并判断第一次运行是否成功。完整的 README 默认提供中英文两版，首屏用一行徽章展示已核实的项目信息，截图和录屏按内容需要选用。

## 快速上手

如果 Codex 已识别该技能，打开要编写文档的项目，再发出请求。

```text
使用 $readme-craft 为当前项目编写 README。
```

使用本地技能副本时，把它的 [SKILL.md](SKILL.md) 路径和目标项目交给 Codex。也可以只更新一个段落，或审核 README 并列出优先修复项。

## 项目文件

- [技能入口](SKILL.md)包含仓库核对、写作和交付检查。
- [审计评分表](references/audit-rubric.md)用六个维度、24 项检查评估 README，满分 100 分。
- [视觉指南](references/visual-design.md)说明怎样安排首屏、语言切换、徽章和可选素材。

## 来源

- 写作流程、源码核对和百分制审计改编自 good-readme。 [技能说明](https://github.com/adewale/good-readme/blob/main/skills/good-readme/SKILL.md) · [评分表](https://github.com/adewale/good-readme/blob/main/skills/good-readme/references/quality-checklist.md)
- 首屏编排和视觉素材选择参考 write-awesome-readme。 [README Patterns](https://github.com/0xCryptoZen/write-awesome-readme/blob/main/references/readme-patterns.md)

## 许可证

[MIT](LICENSE)
