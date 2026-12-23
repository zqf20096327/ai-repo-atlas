# springmusk026/locus

⭐ 21 · Kotlin · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/springmusk026/locus) · 个人维护

**安卓本地优先 AI Agent：自带模型，带 Linux 工作区与可观察浏览器**

运行在 Android 手机上的 AI Agent 应用，把模型接入手机上的 Linux shell（Alpine，免 root，可选安装）、可观察的浏览器、文件、日历与用户服务器。模型来源支持 Anthropic/OpenAI API key、ChatGPT 订阅登录、任意 OpenAI 兼容服务器、手机端 Gemma（LiteRT-LM）与 GGUF（llama.cpp），无 Locus 账号或服务器。每个工具可设 Allow/Ask/Deny，任务输出回执（耗时、改动文件、成本），支持子 Agent、MCP 连接器、计划任务与事件触发。README 注明处于活跃开发中，数据存储方式可能在版本间变化；标注 (next) 的功能尚未进入最新 release。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 模型自选：API key、ChatGPT 订阅、OpenAI 兼容服务器、端侧 Gemma 与 GGUF
- 手机上的 Alpine Linux shell 与 Agent 驱动的浏览器（登录/支付需确认）
- 工具权限 Allow/Ask/Deny，回执记录每任务的改动与成本
- MCP 服务器连接器、最多三个并行子 Agent、计划任务与事件触发

## 适用场景

- 在手机上让 Agent 完成多步骤研究并生成带引用的报告
- 通过 SSH 让 Agent 在自己的服务器上跑长任务
- 用自己的 API key 或端侧模型，不经中间服务器使用 Agent
- 用 Telegram 远程审批后台请求或发起任务

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L6: **An AI agent that lives on your Android phone and works with the model you choose.**
> L26: Locus gives a capable model hands on your phone: a Linux shell, a browser you can watch, your files, your calendar 
> L44: - Anthropic and OpenAI API keys, your **ChatGPT Plus or Pro plan** through OpenAI's official sign-in (not offered i

## 星数曲线

```mermaid
xychart-beta
    title "springmusk026/locus 星数(近 10 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-22", "2026-12-23"]
    y-axis "stars" 10 --> 22
    line [11, 13, 14, 15, 17, 18, 19, 20, 21, 21]
```

2026-11-24 11 → 2026-12-23 21（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `505859f5d65b` · [字段定义](../../DATASET.md)*
