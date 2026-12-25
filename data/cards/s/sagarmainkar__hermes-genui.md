# sagarmainkar/hermes-genui

⭐ 228 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/sagarmainkar/hermes-genui) · 个人维护

**为 Hermes Agent 聊天回复绘制图表/表格/计算器等交互 UI 的插件**

Hermes Agent 的插件，使 agent 回复以交互式 UI 呈现：图表、表格、逐日计划、带实时图表的计算器、表单、可记忆勾选的清单与分步讲解等 block 直接绘制在 Hermes Desktop 与 Webapp 聊天中。模型决定展示什么内容，插件负责渲染样式，跟随明暗主题与语言数字格式。要求 Hermes 0.22.5+，经 hermes 插件命令安装；Telegram、CLI 等无渲染环境自动回退为文本与 Markdown 表格；Today 页与自建仪表盘需另行配置 MCP 数据源或网络搜索。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在聊天中渲染图表、表格、计划、计算器、表单、清单等交互 block
- 图表可点击查看完整数值，新增 gauge/funnel/treemap 等九种图表类型
- 无渲染能力的渠道（Telegram/CLI/手机 App）回退为文本与 Markdown 表格
- 照片功能无需 API key，来源包括 Wikimedia Commons 与 Openverse

## 适用场景

- 让 agent 用趋势图和价格卡片对比多只股票而非一段文字
- 生成并保存个人助理 Today 页与执行仪表盘
- 在聊天中做 401(k) 等带滑杆的 what-if 计算

## 场景标签

 · 领域:AI Agent/前端渲染

## 证据(README 行号)

> L35: The model decides **what** to show. The plugin decides **how** it looks, so every answer comes out in one
> L63: You need Hermes Agent 0.22.5 or later with Hermes Desktop or the
> L113: |**Hermes dashboard** (`hermes dashboard`)|❌ shows a raw `::blocks` line|❌|Nothing to switch on: it has no block r

## 星数曲线

```mermaid
xychart-beta
    title "sagarmainkar/hermes-genui 星数(近 24 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 127 --> 237
    line [136, 137, 140, 141, 142, 146, 159, 171, 173, 176, 180, 184, 194, 195, 197, 199, 202, 204, 210, 214, 219, 224, 225, 228]
```

2026-11-26 136 → 2026-12-25 228（+92）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `23e11b5cf3e3` · [字段定义](../../DATASET.md)*
