# sagarmainkar/hermes-genui

⭐ 142 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/sagarmainkar/hermes-genui) · 个人维护

**为 Hermes Agent 聊天回复绘制图表、表格、计算器等生成式 UI 的插件**

面向 Hermes Agent（0.22.5+）的插件，让 agent 在 Hermes Desktop 与 Webapp 的聊天回复中输出交互式 UI 块：图表、表格、逐日计划、照片条、带实时图表的计算器、表单、可记住勾选状态的清单与分步讲解。模型决定展示什么，插件统一渲染样式，跟随明暗主题与本地数字格式。0.3 版新增由一句话配置的个人助理维护的 Today 页、基于自身数据（MCP 服务器）的可保留侧边栏仪表盘。Telegram 与 CLI 等后端场景降级为文本输出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型决定内容、插件决定渲染的生成式 UI 机制，统一可访问样式
- Today 个人助理每 30 分钟检查邮件与日历，跟踪账单、续订、订单与待回复
- 从 MCP 服务器与工具返回的数据绘制仪表盘，可保留为侧边栏页并刷新
- 照片来源无需 API key（Wikimedia Commons/Openverse），可选接入 Unsplash/Pexels/Tavily

## 适用场景

- 在聊天中直接获得股票对比图表而非一段文字
- 生成旅行逐日计划并配照片与要点卡片
- 用自己的数据（邮件、日历、MCP 工具）生成可保留刷新的仪表盘
- 让 agent 以交互式计算器回答理财类问题

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L9: **Ask "How's the market?" and get a chart, not a paragraph.** Hermes GenUI lets your Hermes agent answer with
> L34: The model decides **what** to show. The plugin decides **how** it looks, so every answer comes out in one
> L60: You need Hermes Agent 0.22.5 or later with Hermes Desktop or the

## 星数曲线

```mermaid
xychart-beta
    title "sagarmainkar/hermes-genui 星数(近 20 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 15 --> 153
    line [26, 28, 33, 35, 42, 52, 62, 67, 91, 109, 119, 128, 127, 128, 133, 136, 137, 140, 141, 142]
```

2026-11-08 26 → 2026-11-30 142（+116）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `ab726d340939` · [字段定义](../../DATASET.md)*
