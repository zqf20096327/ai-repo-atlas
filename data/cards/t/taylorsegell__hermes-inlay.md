# taylorsegell/hermes-inlay

⭐ 57 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/taylorsegell/hermes-inlay) · 个人维护

**Hermes Desktop 插件：在聊天回复中内嵌图表、表格与表单**

面向 Hermes Desktop 的 generative-ui 插件：当 agent 回复用可视化更易读时，直接在聊天中渲染一块面板，含指标、可排序表格、折线/柱状图、可点击的按钮/选项/表单等 12 类 block（1-12 块，容器嵌套最多三层）。用户正常提问即可触发，无需点名插件；CLI/Telegram 等纯文本场景回退为文字。点击仅以用户名义发送一条聊天消息，面板本地构建，不做额外网络调用，支持 13 套主题与自定义强调色。依赖 Hermes 1.0.4+ 与 jsonschema 包。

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

- 聊天内渲染指标/表格/图表/表单等 12 类 block 面板
- 点击交互仅发送一条聊天消息，不能执行工具或改设置
- 13 套主题（明/暗）+ 自定义强调色，一次设置全局生效
- 面板本地构建，仅与本地 Hermes 通信

## 适用场景

- 把一周订单数据一句话生成仪表盘
- 让 agent 用表格对比套餐选项而非长文
- 在聊天里用按钮/表单收集用户选择

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L11: Hermes Inlay is a plugin for Hermes Desktop that lets the agent answer with a small board, drawn right in the chat,
> L96: - The plugin sends nothing anywhere. The desktop half only talks to your local Hermes, and the build fails if the b

## 星数曲线

```mermaid
xychart-beta
    title "taylorsegell/hermes-inlay 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 38 --> 58
    line [39, 57]
```

2026-12-25 39 → 2026-12-26 57（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `45636282afe0` · [字段定义](../../DATASET.md)*
