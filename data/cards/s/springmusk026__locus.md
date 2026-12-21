# springmusk026/locus

⭐ 20 · Kotlin · AGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/springmusk026/locus) · 个人维护

**Android 本地优先 AI Agent，自选模型并驱动手机工具**

运行在 Android 手机上的本地优先 AI Agent：用户自带模型（Anthropic/OpenAI API key、ChatGPT 账号登录、OpenAI 兼容服务器或端上 Gemma/GGUF 模型），无 Locus 账号与服务器，密钥加密存于设备。Agent 可使用 Alpine Linux shell、可控浏览器、SSH、MCP 连接器，具备子 Agent 并行、计划模式、任务回执、记忆管理与审批机制。通过 GitHub APK、Google Play 封测分发，需 64 位 Android 8.0+。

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

- 多模型接入：API key、ChatGPT 计划、OpenAI 兼容服务器、端上 Gemma 与 GGUF（llama.cpp）
- 内置 Alpine Linux shell、可控浏览器与 MCP 服务器连接
- 每项工具 Allow/Ask/Deny 权限，外发数据先询问
- 子 Agent 并行、任务回执、模型回退与成本核算

## 适用场景

- 在手机上让 Agent 操作 shell、浏览器与文件完成多步任务
- 用自带 API key 或端上模型，不经中间服务器使用 AI
- 通过 Telegram 远程审批或启动后台定时任务

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L6: **An AI agent that lives on your Android phone and works with the model you choose.**
> L26: Locus gives a capable model hands on your phone: a Linux shell, a browser you can watch, your files, your calendar 
> L35: - **Your model, your keys, no middleman.** Anthropic, OpenAI, a ChatGPT plan, any OpenAI-compatible server or a mod

## 星数曲线

```mermaid
xychart-beta
    title "springmusk026/locus 星数(近 10 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-21"]
    y-axis "stars" 9 --> 21
    line [10, 11, 13, 14, 15, 17, 18, 19, 20, 20]
```

2026-11-22 10 → 2026-12-21 20（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `795fa775f410` · [字段定义](../../DATASET.md)*
