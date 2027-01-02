# tezra-io/fermix

⭐ 25 · Elixir · MIT · 推送 2027-01-01 · [GitHub](https://github.com/tezra-io/fermix) · [官网](https://fermix.ai) · 组织维护

**自托管个人 AI 代理守护进程，经聊天渠道触达用户**

以 Elixir/OTP 编写的自托管 AI 代理平台，作为后台守护进程运行在本机，通过 Telegram、WhatsApp、Slack、Discord、Signal、iMessage 与本地 CLI 等渠道接入同一代理循环。用户自带模型提供商密钥（九家提供商含本地 Ollama，支持主选与回退链），无官方云服务，配置与历史存于 ~/.fermix。支持定时任务、语音转写、插件签名校验。安装方式含 Homebrew、Linux 包管理器脚本与自解压二进制；从源码构建需 Elixir ≥1.18、Erlang/OTP 28 与 Zig。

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

- 单一 BEAM VM 内运行代理、并发会话与进程内子代理，无外部消息代理
- 九个模型提供商可选，支持主选加自动回退链，子代理可绑定独立模型
- 定时任务（摘要/监视/提醒/检查）持久化并在重启后存活，失败经收件箱通知并走审批流
- 语音留言经可插拔后端（openai/xai/deepgram）转写后进入代理

## 适用场景

- 在自己的机器上运行个人 AI 代理并通过常用聊天软件交互
- 配置定时摘要、监视与提醒任务并推送到指定频道
- 用本地 Ollama 免密钥跑通代理，再按需切换云端提供商

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L15: Fermix is a personal, self-hosted AI agent: it runs as a background service on your own machine and reaches you thr
> L18: - **Reaches you anywhere.** Telegram, WhatsApp, Slack, Discord, Signal, iMessage (on a Mac), and a local CLI all te
> L19: - **Bring your own model.** Nine providers — OpenAI, OpenAI Codex, Anthropic, SpaceXAI, OpenRouter, Mistral, Venice

## 星数曲线

```mermaid
xychart-beta
    title "tezra-io/fermix 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-24", "2027-01-02"]
    y-axis "stars" 23 --> 26
    line [24, 25, 25]
```

2026-12-04 24 → 2027-01-02 25（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `6822a1d048b7` · [字段定义](../../DATASET.md)*
