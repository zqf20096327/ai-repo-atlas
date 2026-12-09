# modelflare-ai/AnyModelBot

⭐ 5,380 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/modelflare-ai/AnyModelBot) · [官网](https://anymodel.bot/) · 组织维护 · 中文 README

**跑在自己电脑上的多模型 AI 机器人团队，可接微信/飞书**

AnyModelBot 是 Windows/macOS/Linux 桌面应用（另有 Docker、命令行、本地网页控制台），让用户创建多个各自带人设、默认模型、工作区和记忆的 AI 机器人。机器人可读写文件、执行命令、经审批操作桌面，并接入微信、飞书、Telegram、Slack、Discord、WhatsApp。模型通过 Modelflare 一个 Key 按量付费调用，或用自己的官方 API Key 直连厂商；对话、记忆、文件和 Key 留在本地设备。源码运行需 Node.js 22.13+ 与 Go 1.26.8+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多机器人各带人设、模型、工作区、记忆与三档权限
- 后台任务、定时规则、预算控制与审批卡片
- 微信/飞书/Telegram/Slack/Discord/WhatsApp 渠道接入
- 内置电脑操作（Cua Driver）与图片视频生成

## 适用场景

- 在微信或飞书里随时使唤自己的 AI 机器人干活
- 让机器人定时执行查价、整理文件等后台任务
- 本地保存对话与记忆、用自己的 API Key 直连厂商

## 场景标签

`AI 助手` `聊天机器人` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L46: AnyModelBot 是跑在 Windows / macOS / Linux 上的 AI 机器人团队。每个机器人有自己的人设、默认模型、工作区和记忆；可在应用内聊天，也可接入微信、飞书、Telegram、Slack、Discor
> L219: - **或者用自己的官方 API Key。** 支持 OpenAI、Anthropic、Google Gemini、xAI、DeepSeek、Kimi、GLM、Qwen、MiniMax 和 Mistral。Key 只存在你的设备
> L292:  架构：Electron 外壳、命令行或 Docker 启动 Node.js + TypeScript 后端，后端包含 Preact 界面、SQLite、DSH 智能体运行时和渠道适配，再调用内置的 magpie 网关，由它连到

## 星数曲线

```mermaid
xychart-beta
    title "modelflare-ai/AnyModelBot 星数(近 26 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09"]
    y-axis "stars" 2775 --> 5616
    line [3011, 3186, 3424, 3627, 3812, 4059, 4291, 4435, 4627, 4788, 4854, 4963, 4973, 4993, 5008, 5002, 5007, 5108, 5309, 5320, 5330, 5333, 5335, 5350, 5374, 5380]
```

2026-11-10 3,011 → 2026-12-09 5,380（+2,369）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `3b3e48616fa6` · [字段定义](../../DATASET.md)*
