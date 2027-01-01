# sepivip/SeekerClaw

⭐ 324 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/sepivip/SeekerClaw) · [官网](https://seekerclaw.xyz) · 个人维护

**把 Android 手机变成 24/7 个人 AI agent 的应用**

Android 端的常驻 AI agent 应用：在手机上运行一个 on-device agent harness，通过 Telegram 或 Discord 与用户对话，提供设备控制（电池/定位/相机/联系人/应用/剪贴板/语音合成）、长期记忆、定时任务、网页搜索、22 个内置技能与 MCP 远程工具，并可在用户设定限额内执行 Solana 交换、转账与 DCA 订单。模型自选：Claude、OpenAI、xAI Grok、OpenRouter 或任意 OpenAI 兼容端点；模型推理发生在提供方服务器。安装途径为 Google Play、GitHub Releases APK 或 Solana dApp Store。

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

- 手机常驻 agent，经 Telegram/Discord 交互，仅处理所有者消息
- 5 个模型提供方可随时切换，支持 /model 与 /think 命令
- 设备能力（相机、定位、钱包等）经聊天内确认或限额自动签名
- 安全机制：Android Keystore 加密密钥、工作区路径约束、shell 命令白名单、MCP 工具定义哈希校验

## 适用场景

- 在 Telegram/Discord 里让手机上的 agent 帮忙查资料、设提醒、执行定时任务
- 让 agent 读取相机画面并理解图像内容
- 在自设单笔与每日限额内让 burner 钱包自动执行 Solana 交易
- 接入自己的 OpenAI 兼容端点控制数据流向

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L28: **SeekerClaw puts a personal AI agent on your Android phone.** It runs around the clock in the background, and you 
> L30: Bring your own model: Claude, OpenAI, xAI Grok, OpenRouter, or any OpenAI-compatible endpoint. The model answers fr
> L86: "Harness" means the code around a language model that makes it an agent: the loop that calls the model, runs the to

## 星数曲线

```mermaid
xychart-beta
    title "sepivip/SeekerClaw 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 321 --> 325
    line [322, 323, 322, 323, 324, 324]
```

2026-12-02 322 → 2027-01-01 324（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `aff7a1302fcf` · [字段定义](../../DATASET.md)*
