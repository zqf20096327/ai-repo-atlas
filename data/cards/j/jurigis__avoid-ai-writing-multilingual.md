# jurigis/avoid-ai-writing-multilingual

⭐ 26 · NOASSERTION · 推送 2026-11-19 · [GitHub](https://github.com/jurigis/avoid-ai-writing-multilingual) · 个人维护

**面向多语言的 AI 写作模式检测提示词技能集，适配主流 AI 工具**

基于 Conor Bronsdon 的 avoid-ai-writing 技能（MIT 许可）扩展的多语言版本，提供德语、罗马尼亚语、意大利语、法语、瑞典语五个 SKILL.md 提示词文件。用户提交文本后，技能按 P0/P1/P2 严重度标记 AI 写作模式并默认改写去除，可切换仅检测模式。模式要求有统计学来源佐证，而非从英语翻译；支持按博客、学术、LinkedIn 等语境档案调节严格度。通过 Claude Code 插件市场安装，也可粘贴至 ChatGPT、Cursor 等工具使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五个语言专属 SKILL.md，每种语言含 40+ 有文献引用的模式
- 标记→改写→二次自查的工作流，支持仅检测模式
- 按语境档案（博客/学术/LinkedIn 等）调节检测严格度
- 提供新增语言的研究流程与 PR 质量清单

## 适用场景

- 发布 LinkedIn 或新闻稿前检查并去除 AI 痕迹
- 为非英语文本配置本地化的 AI 写作审查提示词
- 在 Claude Code 中用斜杠命令改写多语言文稿

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L5: Each `skills/avoid-ai-writing-XX/SKILL.md` file is grounded in **statistically documented, language-native AI writin
> L21: You give it text. It:
> L24: 2. **Rewrites** the text with those patterns removed (default mode)

## 星数曲线

```mermaid
xychart-beta
    title "jurigis/avoid-ai-writing-multilingual 星数(近 6 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-12-19", "2026-12-20"]
    y-axis "stars" 21 --> 27
    line [22, 23, 24, 25, 26, 26]
```

2026-11-21 22 → 2026-12-20 26（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `1224219b1480` · [字段定义](../../DATASET.md)*
