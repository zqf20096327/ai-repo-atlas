# sagarmainkar/hermes-genui

⭐ 180 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/sagarmainkar/hermes-genui) · 个人维护

**Hermes Agent 的生成式 UI 插件：聊天中直接绘出图表/表格/计算器**

面向 Hermes Agent 的插件，在 Hermes Desktop 与 Webapp 的聊天回复中渲染交互式 UI 面板：图表、表格、日程计划、带实时图表的计算器、表单、可记住勾选状态的清单和分步讲解图。模型决定展示什么内容，插件决定呈现样式，支持浅色/深色主题与本地化数字格式。0.4 版引入可持续编辑的画板、全屏与 PNG/CSV/Markdown 导出、追问建议，并通过精简模型指南降低 token 消耗。需 Hermes Agent 0.22.5+，通过 hermes plugins install 安装；Telegram/CLI 场景自动回退为文本。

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

- 聊天回复内渲染图表、表格、计划、计算器、表单等交互式 UI 块
- 画板可就地更新，保留勾选/滑块等状态，支持全屏与 PNG/CSV/Markdown 导出
- 精简版指南使小模型与本地模型渲染成功率提升（评估集 17→28/34）
- 照片块默认无 key 可用（Wikimedia/Openverse），可选接 Unsplash/Pexels/Tavily

## 适用场景

- 让 Hermes Agent 用图表和仪表盘回答行情、账单等数据问题
- 在聊天中生成可交互的旅行计划、清单并持续修改
- 把解释类问题（如 transformer 原理）呈现为分步图解

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L9: **Ask "How's the market?" and get a chart, not a paragraph.** Hermes GenUI lets your Hermes agent answer with
> L35: The model decides **what** to show. The plugin decides **how** it looks, so every answer comes out in one
> L71: hermes plugins install sagarmainkar/hermes-genui --enable   # add -p <profile> for a profile other than default

## 星数曲线

```mermaid
xychart-beta
    title "sagarmainkar/hermes-genui 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 11 --> 195
    line [26, 28, 33, 35, 42, 52, 62, 67, 91, 109, 119, 128, 127, 128, 133, 136, 137, 140, 141, 142, 146, 159, 171, 173, 176, 180, 180]
```

2026-11-08 26 → 2026-12-08 180（+154）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `716fba01d574` · [字段定义](../../DATASET.md)*
