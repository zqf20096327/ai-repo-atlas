# modelflare-ai/AnyModelBot

⭐ 5,401 · TypeScript · MIT · 推送 2026-12-13 · [GitHub](https://github.com/modelflare-ai/AnyModelBot) · [官网](https://anymodel.bot/) · 组织维护 · 中文 README

**本地优先的多模型 AI 机器人桌面应用，可接入聊天渠道干活**

AnyModelBot 是跑在 Windows/macOS/Linux 上的桌面 AI 机器人应用（Electron + Node.js + SQLite），每个机器人有独立人设、默认模型、工作区与记忆，可读写文件、沙箱执行命令、在授权后操作桌面，越界写入需审批。模型经 Modelflare 一个 Key 按量付费，或用各厂商官方 API Key 直连；可接入微信、飞书、Telegram、Slack、Discord、WhatsApp。支持后台任务、定时规则、预算限制、审批卡片、技能导入与群聊。模型请求经 Modelflare 时会保留请求日志，生图生视频目前只能经 Modelflare 使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 机器人具备文件读写、沙箱命令执行与三档权限（只读/工作区/完全）
- 接入微信、飞书、Telegram、Slack、Discord、WhatsApp 六个聊天渠道
- 后台任务与定时规则，带预算限制与审批卡片机制
- 通过 Modelflare 一个 Key 使用 70+ 模型，或官方 API Key 直连厂商

## 适用场景

- 让机器人在本机整理文件夹、处理文档并生成报告
- 在微信/飞书里随时向自己的机器人提问并接收后台任务结果
- 定时监控（如价格低于阈值提醒）并保留执行记录可审计

## 场景标签

`AI 助手` `聊天机器人` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L46: AnyModelBot 是跑在 Windows / macOS / Linux 上的 AI 机器人团队。每个机器人有自己的人设、默认模型、工作区和记忆；可在应用内聊天，也可接入微信、飞书、Telegram、Slack、Discor
> L48: 对话、记忆、文件和 API Key 留在你的设备上。模型可走 Modelflare（登录后按用量付费），或使用自己的官方 API Key 直连厂商。AnyModelBot 本身没有订阅费。
> L219: - **或者用自己的官方 API Key。** 支持 OpenAI、Anthropic、Google Gemini、xAI、DeepSeek、Kimi、GLM、Qwen、MiniMax 和 Mistral。Key 只存在你的设备

## 星数曲线

```mermaid
xychart-beta
    title "modelflare-ai/AnyModelBot 星数(近 23 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-20"]
    y-axis "stars" 4800 --> 5455
    line [4854, 4963, 4973, 4993, 5008, 5002, 5007, 5108, 5309, 5320, 5330, 5333, 5335, 5350, 5374, 5380, 5388, 5389, 5391, 5395, 5394, 5398, 5401]
```

2026-11-21 4,854 → 2026-12-20 5,401（+547）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `46f8b217475c` · [字段定义](../../DATASET.md)*
