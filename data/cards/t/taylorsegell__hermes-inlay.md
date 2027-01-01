# taylorsegell/hermes-inlay

⭐ 88 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/taylorsegell/hermes-inlay) · 个人维护

**Hermes Desktop 插件：在聊天回复内绘制图表、表格与表单**

面向 Hermes Desktop 的插件，让 agent 在聊天中以画板形式呈现回复：支持指标、表格、折线/柱状图、文本、容器与三类可交互块（按钮、选项、表单），单板最多 12 个块并提供各块的数量限制。点击交互只以用户名义发送一条聊天消息，不运行工具或更改设置。提供 13 套主题与强调色配置，画板与答案以 JSON 存储在本地。安装依赖 Hermes 1.0.4+ 与 jsonschema 包；作者声明仅在 macOS Apple silicon 上手动验证，版本 0.1.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 在聊天中渲染含图表、表格、指标的画板（1-12 个块）
- 三类可交互块：按钮、多选、表单（点击仅发送一条聊天消息）
- 13 套主题与强调色、间距、数字格式设置
- 数据不外发，画板以 JSON 存于本地目录

## 适用场景

- 让 agent 用仪表盘代替长文本汇报一周数据
- 在聊天中用表格对比多个方案
- 通过点击按钮或填写表单向 agent 回复

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L11: Hermes Inlay is a plugin for Hermes Desktop that lets the agent answer with a small board, drawn right in the chat,
> L15: You need Hermes 1.0.4 or later.

## 星数曲线

```mermaid
xychart-beta
    title "taylorsegell/hermes-inlay 星数(近 7 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 35 --> 92
    line [39, 57, 61, 67, 83, 87, 88]
```

2026-12-25 39 → 2027-01-01 88（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `4a7f7125444b` · [字段定义](../../DATASET.md)*
