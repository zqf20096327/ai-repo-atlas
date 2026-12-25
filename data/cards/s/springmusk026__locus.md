# springmusk026/locus

⭐ 22 · Kotlin · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/springmusk026/locus) · 个人维护 · 中文 README

**Android 本地优先 AI 代理：自带模型，代理操作手机**

运行在 Android 手机上的本地优先 AI 代理应用：把用户自选的模型接入手机上的工具集——Linux shell、可观察的浏览器、文件、日历、SSH 服务器与 MCP 连接器，支持计划模式、最多三个并行子代理、任务回执与逐步审批。模型侧支持 Anthropic/OpenAI 密钥、ChatGPT 订阅登录、OpenAI 兼容服务器及端侧 Gemma/GGUF 模型。无 Locus 账号与服务器，密钥加密存于设备。处于活跃开发期，数据存储方式仍可能变动，部分功能尚未进入正式发布版。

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

- 多模型接入：API 密钥、ChatGPT 订阅、OpenAI 兼容服务器、端侧 Gemma 与 GGUF（llama.cpp）
- Linux shell（Alpine，免 root）与可观察的受控浏览器
- 工具 Allow/Ask/Deny 权限分级与数据外发前审批
- 计划模式、并行子代理、任务回执与上下文压缩

## 适用场景

- 在手机上让代理执行多步骤研究与编码任务并逐步审批
- 用自己持有的 API 密钥或本地服务器模型驱动代理，不经中间方
- 通过 Telegram 远程审批或启动后台定时任务
- 让代理操作自己的服务器与 MCP 连接器完成运维类工作

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L6: **An AI agent that lives on your Android phone and works with the model you choose.**
> L44: - Anthropic and OpenAI API keys, your **ChatGPT Plus or Pro plan** through OpenAI's official sign-in (not offered i
> L36: - **A real agent, not a chat box.** A Linux shell with Python, Node and git, a browser it drives while you watch, S

## 星数曲线

```mermaid
xychart-beta
    title "springmusk026/locus 星数(近 9 点)"
    x-axis ["2026-11-26", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 13 --> 23
    line [14, 15, 17, 18, 19, 20, 21, 22, 22]
```

2026-11-26 14 → 2026-12-25 22（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `9d27991181e7` · [字段定义](../../DATASET.md)*
