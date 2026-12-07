# sepivip/SeekerClaw

⭐ 322 · JavaScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/sepivip/SeekerClaw) · [官网](https://seekerclaw.xyz) · 组织维护

**把 Android 手机变成 24/7 个人 AI agent 的应用**

面向 Android 14+（arm64）手机的个人 AI agent 应用，在后台持续运行，用户通过 Telegram 或 Discord 与其对话。Agent 部分是设备端的 Node.js harness（由 OpenClaw gateway 移植而来，保留其 workspace 文件与技能格式），模型本身以 bring-your-own-model 方式接入五类 provider。能力包括调用手机设备功能、长期记忆、定时任务、网页搜索、22 个内置技能与 MCP 远程工具，可选接入 Solana 钱包在限额内交易与支付。安装方式为 Google Play 或 APK。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 设备端 agent harness，支持 Claude/OpenAI/xAI Grok/OpenRouter 及任意 OpenAI 兼容端点，可随时切换模型
- 可调用手机设备：电池、定位、相机（含图像理解）、通讯录、应用、剪贴板、语音合成
- 22 个内置技能、第三方伙伴技能、Markdown 自定义技能与 MCP 远程工具
- 安全模型：owner gate、workspace 路径限制、Android Keystore 加密密钥、burner 钱包限额签名

## 适用场景

- 在 Telegram/Discord 里让 AI agent 帮我执行定时提醒和日常任务
- 让手机上的 agent 帮我查资料、读网页、调用相机理解图片
- 在设定限额内让 agent 自主操作 Solana burn 钱包做交易

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L28: **SeekerClaw puts a personal AI agent on your Android phone.** It runs around the clock in the background, and you 
> L30: Bring your own model: Claude, OpenAI, xAI Grok, OpenRouter, or any OpenAI-compatible endpoint. The model answers fr
> L86: "Harness" means the code around a language model that makes it an agent: the loop that calls the model, runs the to

## 星数曲线

```mermaid
xychart-beta
    title "sepivip/SeekerClaw 星数(近 10 点)"
    x-axis ["2026-11-07", "2026-11-10", "2026-11-11", "2026-11-14", "2026-11-22", "2026-11-25", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-07"]
    y-axis "stars" 318 --> 325
    line [319, 320, 321, 322, 323, 324, 322, 323, 322, 322]
```

2026-11-07 319 → 2026-12-07 322（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `98202f6b7163` · [字段定义](../../DATASET.md)*
