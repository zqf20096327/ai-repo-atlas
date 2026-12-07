# mensfeld/pocketrb

⭐ 37 · Ruby · MIT · 推送 2026-12-01 · [GitHub](https://github.com/mensfeld/pocketrb) · 个人维护

**Ruby 轻量 AI agent 框架：多 LLM 接入与多渠道助手**

以 Ruby gem 形式发布的 agent 框架，提供 CLI 聊天、Telegram/WhatsApp 机器人与 gateway 模式接入五种 LLM 通道（Anthropic API、Claude CLI 订阅、OpenRouter、OpenAI 兼容服务器、RubyLLM）。内置文件读写、shell 执行、浏览器自动化、网页抓取等工具，配合 JSON 关键词记忆（无向量库依赖）、IDENTITY/MEMORY.md 人格文件、运行时可创建的 SKILL.md 技能、cron 定时任务，以及超过 40 条消息或约 50k token 后的上下文压缩。WhatsApp 需外部 whatsapp-web.js 桥接与额外 gem。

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

- 五种 provider 通道，含 OpenAI 兼容本地模型服务器（vLLM/llama.cpp/Ollama 等）
- JSON 关键词记忆系统，无向量数据库等外部依赖
- 运行时通过 skill_create 工具创建新技能，人格与工作区分离（Personas）
- CLI/Telegram/WhatsApp 多渠道并行运行与 cron 定时任务

## 适用场景

- 在终端或 Telegram 上运行一个可操作文件系统与 shell 的助手
- 通过 OpenAI 兼容接口搭配本地模型运行 agent
- 为不同用途配置独立记忆与人格的便携式 agent
- 定时执行巡检类自动化任务并推送到聊天渠道

## 场景标签

`Agent 框架` `聊天机器人` `浏览器自动化` `网页抓取` · 领域:Agent 开发

## 证据(README 行号)

> L7: A pocket-sized Ruby AI agent framework with multi-LLM support and advanced capabilities.
> L12: - **Multi-LLM support**: Claude API, OpenRouter, OpenAI-compatible APIs, RubyLLM, Claude CLI (subscription)
> L53: - `-p, --provider PROVIDER` - LLM provider (anthropic, openrouter, openai_compatible, ruby_llm, claude_cli)

## 星数曲线

```mermaid
xychart-beta
    title "mensfeld/pocketrb 星数(近 3 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-12-07"]
    y-axis "stars" 36 --> 39
    line [38, 37, 37]
```

2026-11-07 38 → 2026-12-07 37（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `7c522826790e` · [字段定义](../../DATASET.md)*
