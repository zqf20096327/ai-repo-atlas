# anak1n-twelf/rune-betterui

⭐ 50 · JavaScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/anak1n-twelf/rune-betterui) · 个人维护 · 中文 README

**OpenCode Rune 插件：把模型回复渲染成可交互的原生卡片**

面向 OpenCode Rune 的 generative-UI 插件：模型在隐藏注释中写一段小程序，插件对照封闭目录校验后，用 Rune 原生组件在回复下方绘制图表、表格、时间线、表单、选项等卡片；用户点击或输入会作为下一条消息回传给模型。目录含 100+ 名称（约 75 个组件），模型代码不可执行 HTML/JS、无宿主访问，目录外内容被丢弃。安装需下载 release zip 放入插件目录，并复制 skill 文件教模型语法；要求插件契约 1.22，MIT 许可。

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

- 模型输出经封闭目录校验后渲染为 Rune 原生卡片，无 HTML/JS 执行与宿主访问
- 100+ 名称（约 75 个组件）目录：图表、DataTable、表单、向导、滑块等
- 卡片可交互回传：选项、表单校验、向导结果作为用户消息回复模型
- 17 种样式、深浅色适配，卡片可展开/固定/复制/跨会话导入

## 适用场景

- 让模型用表格对比多个方案或高亮最低价
- 把上周销售数据以图表形式展示
- 让模型给出部署策略选项并点选回复
- 通过带校验的表单向模型提交结构化信息

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: **Interactive answers for OpenCode Rune: charts, tables, timelines, forms and choices that reply, drawn as native ca
> L61: 2. Restart Rune and enable the plugin when it asks. Requires OpenCode Rune with plugin contract **1.22**.

## 星数曲线

```mermaid
xychart-beta
    title "anak1n-twelf/rune-betterui 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-27"]
    y-axis "stars" 39 --> 51
    line [40, 42, 50]
```

2026-12-21 40 → 2026-12-27 50（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `b5ad6b3e5c5e` · [字段定义](../../DATASET.md)*
