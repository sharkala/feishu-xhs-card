# feishu-xhs-card

用可编辑飞书白板制作 1080x1440 小红书卡片的 Codex / Agent Skill。

## Card types

- `TextCard` (`T01-T11`): 标题、观点、引用、清单、流程和结论。
- `ImageCard` (`I01-I13`): 主图、对比图、步骤图、长截图和手机截图。

默认视觉系统为 **Editable Editorial Grid**：藏蓝粗线网格、白与雾蓝分区、超大中文标题、编号导航与底部结论条。每张卡片对应一个独立、可编辑的飞书白板。

## Install

将本仓库克隆到用户技能目录：

```bash
git clone git@github.com:sharkala/feishu-xhs-card.git ~/.agents/skills/feishu-xhs-card
```

需要 `lark-cli`、飞书用户身份授权和 `@larksuite/whiteboard-cli`。详细工作流、模板编号和画板 QA 规则见 `SKILL.md`。

## Structure

- `SKILL.md`: 技能入口与制作工作流
- `references/template-catalog.md`: T01-T11 / I01-I13 稳定模板编号
- `references/editable-editorial-grid.md`: 默认分享卡视觉规范
- `evals/evals.json`: 典型触发与结果测试用例

## License

MIT
