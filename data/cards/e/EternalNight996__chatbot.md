# EternalNight996/chatbot

⭐ 5 · Python · 推送 2026-12-09 · [GitHub](https://github.com/EternalNight996/chatbot) · [官网](https://github.com/EternalNight996/chatbot) · 个人维护 · 中文 README

**给个人/小团队的本地优先 QQ 多机器人桌面控制台**

Windows 桌面控制台（Tauri 2 + Python sidecar），把多个 QQ 机器人实例、AI 对话、本地长期记忆库 memory-eternal 与渠道发布任务放进一个面板管理。支持 OneBot/SnowCat 便携实例启停与登录检查、人设/值班/防撤回、Edge TTS 与火山 Seed TTS 语音条（含方言音色）、多供应商模型路由（Ark/OpenAI/DeepSeek/Ollama 等），渠道能力可经 MCP 以任务方式被 Agent 调用。数据与记忆库优先留在本机（SQLite + Markdown），渠道发布功能部分仍在开发中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个面板管理多个 QQ 机器人/多个 SnowCat 便携实例，端口隔离
- 内置 memory-eternal 本地记忆库（SQLite + Markdown），自动沉淀并支持人工审核
- Edge TTS 与火山 Seed TTS 2.0/3.0 语音条，201 个音色含方言
- 多供应商模型路由：Ark/OpenAI/DeepSeek/Ollama 等

## 适用场景

- 在一台 Windows 机器上同时管理多个 QQ 机器人
- 让机器人聊天时记住长期信息并可在面板审阅记忆
- 给机器人配置语音条回复与方言音色
- 通过渠道框架编排抖音等平台的发布与评论任务

## 场景标签

`聊天机器人` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L14: **Chatbot** 把多个 QQ 机器人、AI 对话、长期记忆和渠道任务放进一个 Windows 桌面控制台。它不依赖云端账号体系，机器人实例、聊天数据、记忆库和素材都优先留在本机；需要接外部模型或开放平台时，再由你显式配置。
> L56: |渠道|MCP 渠道中台|✅|Agent 可通过 MCP 以任务方式调用渠道能力|

## 星数曲线

```mermaid
xychart-beta
    title "EternalNight996/chatbot 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-11"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-07 5 → 2026-12-11 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `f04fc9d5f6ad` · [字段定义](../../DATASET.md)*
