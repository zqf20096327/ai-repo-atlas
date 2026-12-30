# sagarmainkar/hermes-genui

⭐ 259 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/sagarmainkar/hermes-genui) · 个人维护

**为 Hermes Agent 聊天回复绘制图表、表格、幻灯片等 UI 的插件**

一个 Hermes Agent 插件，让 agent 的回答以交互式 UI 呈现在 Hermes Desktop 与 Webapp 中：图表、表格、日程计划、带实时图形的计算器、表单、清单、分步讲解图，0.6 版新增幻灯片、笔记书页、动态数字影片与视频播放。模型决定展示内容，插件负责渲染样式，跟随深浅色主题与本地数字格式。需要 Hermes 0.22.5+，通过 hermes CLI 或 Desktop 的 Install from Git 安装；Telegram 与 CLI 场景回退为文本输出。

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

- 聊天内交互式 UI：图表/表格/计算器/表单/幻灯片等十余种块
- 模型决定内容、插件决定样式的双层架构，统一主题与数字格式
- 支持 Hermes Desktop、Webapp、手机 App 多端展示，Telegram/CLI 回退文本
- hermes CLI 与 Desktop Install from Git 两种安装方式

## 适用场景

- 问行情数据时直接得到图表而非一段文字
- 生成旅行计划、仪表盘并固定在侧边栏
- 把数字变化播放成动态图表或演示幻灯片

## 场景标签

 · 领域:AI Agent / 前端渲染工具

## 证据(README 行号)

> L66: hermes plugins install sagarmainkar/hermes-genui --enable   # add -p <profile> for a profile other than default
> L9: **Ask "How's the market?" and get a chart, not a paragraph.** Hermes GenUI lets your Hermes agent answer with
> L35: The model decides **what** to show. The plugin decides **how** it looks, so every answer comes out in one

## 星数曲线

```mermaid
xychart-beta
    title "sagarmainkar/hermes-genui 星数(近 23 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30"]
    y-axis "stars" 131 --> 270
    line [142, 146, 159, 171, 173, 176, 180, 184, 194, 195, 197, 199, 202, 204, 210, 214, 219, 224, 225, 228, 235, 239, 259]
```

2026-12-01 142 → 2026-12-30 259（+117）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `5500aca2a1cc` · [字段定义](../../DATASET.md)*
