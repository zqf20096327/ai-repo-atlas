# mensfeld/pocketrb

⭐ 38 · Ruby · MIT · 推送 2026-12-31 · [GitHub](https://github.com/mensfeld/pocketrb) · 个人维护

**Ruby 轻量 AI agent 框架：多 LLM 接入，CLI/Telegram/WhatsApp 运行**

以 Ruby gem 形式发布的 AI agent 框架，支持多 LLM 提供方（Anthropic 默认、OpenRouter、TrustedRouter、OpenAI 兼容接口、RubyLLM、Claude CLI）。提供 CLI 聊天、Telegram 与 WhatsApp 机器人三种通道，内置文件操作、shell 执行、网页抓取、无头 Chromium 自动化、cron 调度等工具；通过 JSON 关键词匹配实现无外部依赖的记忆系统，支持 persona 身份分离、运行时技能创建与上下文压缩（40 条消息或约 50k tokens 触发摘要）。WhatsApp 通道需自备 whatsapp-web.js 桥接与额外 gem。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六种 LLM 接入方式，含 OpenAI 兼容接口连接本地模型（vLLM/llama.cpp/Ollama 等）
- CLI、Telegram、WhatsApp 多通道运行，Gateway 模式可同时启动全部服务
- 无外部依赖的 JSON 记忆系统与 persona 身份/工作区分离
- 内置技能系统，agent 可在运行时用 skill_create 工具创建新技能

## 适用场景

- 用 Ruby 搭建接入自家工具的 LLM agent
- 在 Telegram/WhatsApp 上部署带记忆与定时任务的机器人
- 通过 OpenAI 兼容接口让 agent 使用本地部署的模型

## 场景标签

`Agent 框架` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L7: A pocket-sized Ruby AI agent framework with multi-LLM support and advanced capabilities.
> L12: - **Multi-LLM support**: Claude API, OpenRouter, TrustedRouter, OpenAI-compatible APIs, RubyLLM, Claude CLI (subscr
> L233: ## Providers

## 星数曲线

```mermaid
xychart-beta
    title "mensfeld/pocketrb 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-19", "2027-01-02"]
    y-axis "stars" 36 --> 39
    line [37, 38, 38]
```

2026-12-04 37 → 2027-01-02 38（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `b2a8af9d8e50` · [字段定义](../../DATASET.md)*
