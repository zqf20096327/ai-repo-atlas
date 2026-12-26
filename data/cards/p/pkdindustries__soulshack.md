# pkdindustries/soulshack

⭐ 29 · Go · GPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/pkdindustries/soulshack) · 个人维护

**给 IRC 频道接入 LLM 多模型聊天与工具的机器人**

用 Go 编写的 IRC 聊天机器人，将 IRC 频道/私信对话接入 LLM 完成回答。支持 OpenAI、Anthropic、Gemini、DeepSeek、OpenRouter、Hugging Face、Ollama 多提供商，统一工具系统覆盖 shell 脚本、MCP 服务器、内置文件系统工具与 IRC 原生工具，支持事件驱动的 YAML agent 与后台子 agent。默认启用平台沙箱（macOS sandbox-exec/Linux bwrap）、fail-closed 管理员控制与 TLS+SASL；提供逐频道记忆、上下文预算压缩、SQLite 持久化与流式分块输出。配置支持 CLI 标志、环境变量与严格校验的 YAML，Docker 或源码构建运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多提供商接入：OpenAI/Anthropic/Gemini/DeepSeek/OpenRouter/Hugging Face/Ollama
- 统一工具系统：shell 脚本、MCP 服务器、内置文件系统与 IRC 工具
- 默认沙箱（bubblewrap/sandbox-exec）与 fail-closed 管理员控制
- 事件驱动 YAML agent 与可配置的后台子 agent

## 适用场景

- 在 IRC 频道里部署一个可调用工具的 LLM 问答机器人
- 用本地 Ollama 模型在 IRC 中离线跑对话
- 通过 IRC 命令实时管理配置、管理员与工具加载

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5: **Soulshack** is an advanced IRC chatbot powered by LLMs, designed to bridge traditional chat with modern AI capabil
> L9: - **Multi-Provider Support**: Works with OpenAI, Anthropic, Google Gemini, DeepSeek, OpenRouter, Hugging Face, and O
> L14: - **YAML Agents & Subagents**: Event-driven YAML agents (URL, op, topic, and command triggers) and background child

## 星数曲线

```mermaid
xychart-beta
    title "pkdindustries/soulshack 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 28 --> 30
    line [29, 29]
```

2026-11-27 29 → 2026-12-26 29（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d653c87c5fe7` · [字段定义](../../DATASET.md)*
