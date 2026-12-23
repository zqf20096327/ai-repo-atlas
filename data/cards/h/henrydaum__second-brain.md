# henrydaum/second-brain

⭐ 704 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/henrydaum/second-brain) · 个人维护

**自托管 AI agent 框架：以微内核+插件构建个人助手**

自托管 AI agent，结构模仿操作系统：内核约 10,700 行标准库 Python，负责任务分发与安全策略；agent 循环、浏览器、模型后端、前端均为可替换插件。提供聊天、文件浏览、共享 Chrome 浏览器自动化、后台定时任务、手机通知，并可通过对话让 agent 自己编写新插件、保存即热加载。零第三方依赖，无 pip/npm 安装，跨平台以源码运行。MIT 许可，2026 年 11 月从零重写为当前内核。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 微内核+插件架构，插件保存即热加载、可由 agent 对话生成
- 与用户共享真实 Chrome 浏览器，手机端可实时接管
- 基于调用链的安全策略（free/ask/never），无人在场时自动拒绝
- 零第三方依赖：模型后端直连各厂商 API，无 vendor SDK

## 适用场景

- 让 agent 在自己的浏览器里代为执行网页任务
- 把每日定时报告推送到手机通知
- 通过对话给助手新增自定义工具与页面

## 场景标签

`Agent 框架` `AI 助手` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L3: Second Brain is a self-hosted AI agent built like an operating system. This GitHub repository comes with two parts: 
> L21: **Any model you like.** Sign in with a ChatGPT plan and no API key, or use Claude, OpenAI, Gemini, OpenRouter, Deep
> L73: - **Zero dependencies.** Every line of Python, kernel and plugins alike, uses the standard library alone. The model

## 星数曲线

```mermaid
xychart-beta
    title "henrydaum/second-brain 星数(近 15 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 688 --> 705
    line [689, 690, 691, 692, 693, 692, 691, 693, 694, 695, 696, 698, 701, 704, 704]
```

2026-11-24 689 → 2026-12-23 704（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `5cf93c4a5c63` · [字段定义](../../DATASET.md)*
