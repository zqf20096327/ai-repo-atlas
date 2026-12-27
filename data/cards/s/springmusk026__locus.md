# springmusk026/locus

⭐ 22 · Kotlin · AGPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/springmusk026/locus) · 个人维护 · 中文 README

**本地优先的 Android AI 代理：自带模型，带 Linux 工作区与可观测浏览器**

运行在 Android 手机上的 AI 代理应用，为所接入的模型提供工具环境：Alpine Linux shell（含 Python/Node/git）、由用户实时观看的受控浏览器、SSH 远程执行、MCP 服务器与 HTTP 连接器、并行子代理。模型来源支持 Anthropic/OpenAI API key、ChatGPT 计划官方登录（Google Play 版不含）、任意 OpenAI 兼容服务器、端侧 Gemma（LiteRT-LM）与端侧 GGUF（llama.cpp）。安全机制为每个工具的 Allow/Ask/Deny 三档权限、外发数据先询问、密钥仅存设备加密存储。应用处于活跃开发期，部分功能尚未进入正式发布版。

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

- 模型来源可自带：API key、ChatGPT 计划登录、OpenAI 兼容服务器、端侧 Gemma/GGUF
- Agent 工具环境含 Linux shell、可观测浏览器、SSH 与 MCP 连接器
- 每个工具 Allow/Ask/Deny 权限分级，密钥不送达模型
- 任务收据、预算控制、模型回退与用量核算

## 适用场景

- 在手机上让代理执行多步骤编码与研究任务
- 通过 Telegram 远程审批后台任务
- 把 Obsidian/Logseq 等本地文件夹交给代理处理
- 在无中间服务器的前提下接入自有模型与密钥

## 场景标签

`编码 Agent` `AI 助手` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L6: **An AI agent that lives on your Android phone and works with the model you choose.**
> L26: Locus gives a capable model hands on your phone: a Linux shell, a browser you can watch, your files, your calendar 
> L44: - Anthropic and OpenAI API keys, your **ChatGPT Plus or Pro plan** through OpenAI's official sign-in (not offered i

## 星数曲线

```mermaid
xychart-beta
    title "springmusk026/locus 星数(近 9 点)"
    x-axis ["2026-11-28", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-22", "2026-12-24", "2026-12-27"]
    y-axis "stars" 13 --> 23
    line [14, 15, 17, 18, 19, 20, 21, 22, 22]
```

2026-11-28 14 → 2026-12-27 22（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `5a4505f76b86` · [字段定义](../../DATASET.md)*
