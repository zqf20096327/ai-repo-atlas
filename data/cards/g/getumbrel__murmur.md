# getumbrel/murmur

⭐ 213 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/getumbrel/murmur) · [官网](https://umbrel.com/murmur) · 组织维护

**自托管 AI agent 聊天前端：多端与 Hermes agent 对话协作**

开源（MIT）客户端应用，为运行在自有硬件上的 Hermes agent 提供聊天界面：支持单聊与群聊（@ 指定某个 agent）、/goal 长任务、共享记忆与偏好、连接 Gmail/Google Calendar/Notion/Slack 等应用，执行发送/删除等操作前需用户确认。可从 Umbrel App Store、桌面安装包（Mac/Windows/Linux）、iOS/Android 获取，也可用 Docker 自行运行或源码开发；模型后端可选云端 API 或本地模型，聊天可导出为 Markdown。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 agent 群聊，@ 提及单个 agent 协作完成任务
- 发送或删除操作前需用户确认（last word 机制）
- 云端（ChatGPT/Claude/Gemini/Grok/OpenRouter）或本地（Ollama）模型可选
- 多端接入：浏览器、桌面、手机、Apple Watch、WhatsApp/Telegram/Matrix

## 适用场景

- 在自有硬件上运行 AI agent 并在多个设备上随时对话
- 让多个 agent 在一个群聊里分工完成页面、邮件、日程等任务
- 不依赖云服务、用本地模型跑 agent

## 场景标签

`多智能体` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L3: Murmur is a free, open-source app for talking with your own AI agents. They live on hardware you own, work with the 
> L35: - **Hermes does the work.** Your agents, their memories and your chats stay in your Hermes. Murmur is the friendly 

## 星数曲线

```mermaid
xychart-beta
    title "getumbrel/murmur 星数(近 25 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 88 --> 222
    line [99, 101, 103, 105, 108, 116, 118, 121, 124, 125, 127, 131, 132, 135, 139, 150, 156, 165, 173, 178, 189, 199, 210, 211, 211]
```

2026-12-03 99 → 2027-01-02 211（+112）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `42fb7c1a7b99` · [字段定义](../../DATASET.md)*
