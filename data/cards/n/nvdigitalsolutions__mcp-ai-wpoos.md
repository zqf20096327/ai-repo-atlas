# nvdigitalsolutions/mcp-ai-wpoos

⭐ 10 · PHP · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/nvdigitalsolutions/mcp-ai-wpoos) · [官网](https://nvdigitalsolutions.com/nvoos) · 组织维护

**给 WordPress/Laravel 站点提供 AI 助手与 MCP 服务器框架**

NV oOS 是面向 WordPress 与 Laravel 的 AI 助手及 MCP 服务器框架，含两个运行时：GPL-3.0-or-later 的 WordPress 插件与专有的 Laravel 12/Octane 运行时，均基于共享的 MIT `lib/core` 引擎。接入 18 家模型提供商（OpenAI、Gemini、Anthropic、DeepSeek、Ollama、LM Studio 等），把站点暴露为 MCP JSON-RPC 2.0 端点，支持创建助手、自定义工具调用与 agentic 工作流；含 34 个可选 addon、98 个 agent skills、约 1,828 个工具。要求 WordPress 6.0+/PHP 8.1+ 或 Laravel 12/PHP 8.2+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 接入 18 家模型提供商，含本地 Ollama 与 LM Studio
- 以 MCP JSON-RPC 2.0（streamable HTTP + SSE）暴露站点能力
- 多许可 monorepo：基础插件 GPL、lib/core MIT、Laravel 运行时专有
- 约 413 个基础工具 + 约 1,415 个 Pro 工具，34 个 addon、98 个 skills

## 适用场景

- 给 WordPress 站点接入 AI 助手并暴露 MCP 工具
- 通过一个 API key 聚合多个 WordPress/Laravel 站点
- 为 Laravel 应用构建 agentic 工作流与助手管理

## 场景标签

`AI 助手` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L18: **NV oOS** is an AI assistant and **MCP server** framework with two runtimes: a **WordPress** plugin (GPL-3.0-or-la
> L29: **License:** GPL-3.0-or-later for the base plugin; MIT for `lib/core`; proprietary for the Laravel runtime (`lib/la
> L145: Real-time AI Orchestration Toolkit / Harness for **WordPress and Laravel** — **NV oOS** is a modular AI framework 

## 星数曲线

```mermaid
xychart-beta
    title "nvdigitalsolutions/mcp-ai-wpoos 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-16"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-13 10 → 2026-12-16 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `b9ef208810c8` · [字段定义](../../DATASET.md)*
