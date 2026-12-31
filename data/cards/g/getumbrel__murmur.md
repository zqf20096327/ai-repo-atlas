# getumbrel/murmur

⭐ 210 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/getumbrel/murmur) · [官网](https://umbrel.com/murmur) · 组织维护

**在自有硬件上与个人 AI agent 对话的多端客户端**

Murmur 是 Umbrel 开发的开源前端应用，底层为 Hermes Agent：agent 运行在用户自有硬件上，Murmur 提供对话界面，支持单聊、群聊（@ 指定 agent）、目标续跑（/goal）、用量统计、Markdown 导出等。接入 Gmail、Google Calendar、Notion、Slack 等应用，发送或删除前需用户确认。可通过浏览器、Mac/PC 安装包、iOS/Android 应用、WhatsApp/Telegram/Matrix 使用；AI 服务可选云端模型或本地模型。暂不接受 pull request。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单聊与群聊模式，@ 提及单个 agent，/goal 目标续跑指令
- 支持浏览器、Mac/PC、iPhone/Android、Apple Watch、WhatsApp/Telegram/Matrix 多端接入
- 操作发送/删除前需用户最终确认
- 可连接 ChatGPT、Claude、Gemini、Grok、Ollama、OpenRouter，或用自有硬件本地运行模型

## 适用场景

- 在自己的硬件上运行并管理个人 AI agent
- 多个 agent 协作完成一项任务（群聊分派）
- 通过手机或即时通讯软件随时访问家中 agent
- 不依赖云端、本地运行模型使用 agent

## 场景标签

`AI 助手` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: Murmur is a free, open-source app for talking with your own AI agents. They live on hardware you own, work with the 
> L19:  Just call. Talk out loud. We answer, and show you what we find. Just call. Talk out loud. We answer, and show you 

## 星数曲线

```mermaid
xychart-beta
    title "getumbrel/murmur 星数(近 25 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 86 --> 221
    line [97, 98, 99, 101, 103, 105, 108, 116, 118, 121, 124, 125, 127, 131, 132, 135, 139, 150, 156, 165, 173, 178, 189, 199, 210]
```

2026-12-01 97 → 2026-12-31 210（+113）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `5c0430b0b3cd` · [字段定义](../../DATASET.md)*
