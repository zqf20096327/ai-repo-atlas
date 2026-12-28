# anak1n-twelf/rune-betterui

⭐ 54 · JavaScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/anak1n-twelf/rune-betterui) · 个人维护

**OpenCode Rune 插件：把模型回复渲染为可交互的原生卡片**

面向 OpenCode Rune 的 UI 插件：模型在隐藏注释中写一段小程序，插件按封闭目录校验后，用 Rune 原生组件在回复下方绘制卡片（图表、表格、时间线、表单、选择项等），用户的点击或输入作为下一条消息回传给模型。目录含约 75 个去重组件、100+ 名称；目录之外的输出被丢弃，模型代码不接触宿主。提供 chalk 画板、动画 emoji 反应与 GIPHY meme（均默认关闭），通过 opencode plugin add 或 zip 手动安装，需插件契约 1.22。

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

- 模型输出在封闭目录内校验后以 Rune 原生卡片渲染，无 HTML/JS/宿主访问
- 选择、表单（含校验）、向导、滑块等交互结果回传给模型，聊天内卡片间状态共享
- 100+ 名称、约 75 个去重组件，含 17 种样式与深浅色适配
- 附画板（本地渲染、不联网）、反应动画与 meme 功能，默认关闭

## 适用场景

- 让模型回答以表格/图表形式呈现数据比较
- 在对话中通过表单和选项卡收集用户决策并回传
- 为 OpenCode 会话添加流程向导与交互式问卷

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L14: The model writes a small program in a hidden ` ` comment. BetterUI checks it against a closed catalog
> L78: opencode plugin add github:anak1n-twelf/rune-betterui#main

## 星数曲线

```mermaid
xychart-beta
    title "anak1n-twelf/rune-betterui 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-27", "2026-12-28"]
    y-axis "stars" 39 --> 55
    line [40, 42, 50, 54]
```

2026-12-21 40 → 2026-12-28 54（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `758561564032` · [字段定义](../../DATASET.md)*
