# anak1n-twelf/rune-betterui

⭐ 59 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/anak1n-twelf/rune-betterui) · 个人维护

**OpenCode Rune 插件：以原生卡片呈现图表/表单等可交互回答**

面向 OpenCode Rune 的插件：模型在隐藏注释中写一个小程序，插件对照封闭组件目录校验后，在模型回复下方绘制原生卡片（图表、表格、时间线、表单、选项等），用户的点击或输入作为下一条消息回传给模型。目录含约 75 个组件、100+ 名称，均使用 Rune 原生组件并支持深浅色与 17 种样式。可选功能：粉笔画板、动画 emoji 反应、GIPHY meme，默认关闭。安装需 OpenCode Rune 且插件契约 1.22。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 封闭目录渲染：目录外内容一律丢弃，模型不产出可执行代码
- 交互回传：选择、表单、向导等用户输入作为消息回复模型
- 约 75 个组件/100+ 名称，含图表、DataTable、表单校验、多卡状态共享
- 两个 SKILL.md 教模型语法；粉笔画板本地绘制、不联网

## 适用场景

- 让模型回答以表格/图表等结构化卡片展示
- 通过表单或选项卡让用户选择策略并回传模型
- 在 OpenCode 中询问可视化内容并获得原生渲染

## 场景标签

`编码 Agent` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L3: **Interactive answers for OpenCode Rune: charts, tables, timelines, forms and choices that reply, drawn as native ca
> L16: The model writes a small program in a hidden ` ` comment. BetterUI checks it against a closed catalog
> L122: opencode plugin add github:anak1n-twelf/rune-betterui#main

## 星数曲线

```mermaid
xychart-beta
    title "anak1n-twelf/rune-betterui 星数(近 6 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 39 --> 60
    line [40, 42, 50, 54, 59, 59]
```

2026-12-21 40 → 2027-01-02 59（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `c7026cfe7bad` · [字段定义](../../DATASET.md)*
