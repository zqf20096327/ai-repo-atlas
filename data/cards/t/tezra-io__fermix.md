# tezra-io/fermix

⭐ 25 · Elixir · MIT · 推送 2026-12-24 · [GitHub](https://github.com/tezra-io/fermix) · [官网](https://fermix.ai) · 组织维护

**自托管的个人 AI agent 守护进程，通过聊天渠道触达用户**

以 Elixir/OTP 实现的自托管个人 AI agent：作为后台守护进程运行在本机，通过 Telegram、WhatsApp、Slack、Discord、Signal、iMessage 与本地 CLI 等渠道接入同一 agent 循环。用户自带模型供应商 API key，支持 9 个 provider 与自动 fallback 链。提供定时任务（摘要、监控、提醒）、语音转写后端配置、插件签名验证、目录授权机制；以单文件自解压二进制分发并安装为 OS 服务，数据保存在 ~/.fermix。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 BEAM VM 内运行持久化 agent、并发会话与进程内子 agent
- 9 个模型 provider 可选主模型并自动 fallback，支持 keyless 本地 Ollama
- 定时任务持久化运行，失败任务按策略重试并通过审批卡确认变更
- 语音留言经可插拔 STT 后端（OpenAI/xAI/Deepgram）转写后进入 agent

## 适用场景

- 在自有机器上运行个人 AI agent 并通过 Telegram/Slack 等聊天工具交互
- 配置定时摘要、监控与提醒任务并投递到指定聊天渠道
- 用语音留言与 agent 交互并自动转写
- 将子 agent 或定时任务指定到更便宜的模型上运行

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5: Elixir-native multi-agent AI platform that runs as a local daemon and reaches you through the chat channels you alre
> L15: Fermix is a personal, self-hosted AI agent: it runs as a background service on your own machine and reaches you thr

## 星数曲线

```mermaid
xychart-beta
    title "tezra-io/fermix 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-24", "2026-12-25"]
    y-axis "stars" 23 --> 26
    line [24, 25, 25]
```

2026-11-26 24 → 2026-12-25 25（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `3eaac6922298` · [字段定义](../../DATASET.md)*
