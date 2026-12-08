# readme-craft

一个用于编写、改版和审核软件项目 README 的 Agent Skill。它从源码、包清单、测试和文档核对项目事实，帮助读者找到真正可用的安装方式和第一个使用示例。对需要展示的项目，也提供首屏布局、截图、录屏、图表和徽章的选用指南。

## 使用

在要处理的项目中，把技能入口交给 Codex，并说明要编写、修改还是审核 README。

```text
请读取 D:\project\readme-craft\SKILL.md，为当前项目编写 README.md。
```

如果客户端已经识别该技能，可以直接写 `使用 $readme-craft，审核当前项目的 README 并列出优先修复项`。也可以只指定一个段落，例如更新快速上手、核对 CLI 参数，或调整首屏视觉。

## 项目文件

- [技能入口](SKILL.md)包含任务选择、仓库核对、编写和交付流程。
- [审计评分表](references/audit-rubric.md)用六个维度、24 项检查评估 README，满分 100 分。
- [视觉指南](references/visual-design.md)说明如何组织首屏，以及什么时候适合用截图、录屏、架构图、表格或徽章。

## 来源

- 写作流程、源码核对和百分制审计改编自 good-readme。 [技能说明](https://github.com/adewale/good-readme/blob/main/skills/good-readme/SKILL.md) · [评分表](https://github.com/adewale/good-readme/blob/main/skills/good-readme/references/quality-checklist.md)
- 首屏编排和视觉素材选择参考 write-awesome-readme。 [README Patterns](https://github.com/0xCryptoZen/write-awesome-readme/blob/main/references/readme-patterns.md)

## 许可证

[MIT](LICENSE)
