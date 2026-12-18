# sagarmainkar/hermes-genui

⭐ 210 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/sagarmainkar/hermes-genui) · 个人维护

**为 Hermes Agent 生成式 UI 的插件：聊天内绘制图表与交互组件**

Hermes Agent 的插件，让 Hermes Desktop 与 Webapp 的聊天回复中直接绘制图表、表格、逐日计划、照片墙、带实时图表的计算器、可记忆勾选状态的清单和分步讲解等交互面板；模型决定展示内容，插件统一渲染样式并适配明暗主题与本地数字格式。0.4 版支持面板就地修改、全屏、导出 PNG/CSV/Markdown、跟进建议；通过精简的模型指南降低 token 消耗以适配小型与本地模型。需 Hermes 0.22.5 及以上，Telegram/CLI 等环境回退为纯文本。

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

- 聊天回复内绘制图表、表格、计划、计算器、表单、清单与讲解面板
- 面板可就地更新、全屏展示，并导出为 PNG、CSV 与 Markdown
- 精简模型指南使小型与本地模型渲染更可靠（评估中 Gemma 31B 好板率 17/34 提升到 28/34）
- 支持 Hermes Desktop、Webapp（含手机浏览器），其他渠道回退文本

## 适用场景

- 让 Hermes agent 用交互图表回答行情对比类提问
- 在聊天中生成并持续修改旅行计划或待办清单
- 把个人邮件日历数据渲染成 Today 页与仪表盘

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L1: Hermes GenUI: charts, tables, timelines, photos, calculators, forms and explainers drawn right in the chat
> L35: The model decides **what** to show. The plugin decides **how** it looks, so every answer comes out in one
> L71: hermes plugins install sagarmainkar/hermes-genui --enable   # add -p <profile> for a profile other than default

## 星数曲线

```mermaid
xychart-beta
    title "sagarmainkar/hermes-genui 星数(近 25 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 99 --> 220
    line [109, 119, 128, 127, 128, 133, 136, 137, 140, 141, 142, 146, 159, 171, 173, 176, 180, 184, 194, 195, 197, 199, 202, 204, 210]
```

2026-11-19 109 → 2026-12-18 210（+101）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `688c872b2eed` · [字段定义](../../DATASET.md)*
