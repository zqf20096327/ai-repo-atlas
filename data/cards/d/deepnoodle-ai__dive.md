# deepnoodle-ai/dive

⭐ 133 · Go · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/deepnoodle-ai/dive) · [官网](https://deepnoodle.ai) · 组织维护

**Go 库：帮开发者在 Go 服务中构建 AI agent**

Dive 是一个用于构建 AI agent 与 LLM 应用的 Go 基础库，由 Deep Noodle 开发，据 README 用于多个生产部署。提供三层能力：统一接入 8+ LLM 提供商的 LLM 接口、带工具调用循环与 hooks 的 agent 层、以及含 Read/Write/Bash/WebSearch 等的内置工具集。支持会话持久化、流式输出、技能加载、结构化输出、OpenTelemetry 追踪；experimental/ 目录提供压缩、子 agent、沙箱隔离、MCP 客户端与 CLI 等无稳定性保证的包。通过 go get 安装，需自行配置 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 LLM 接口接入 Anthropic/OpenAI/Google/Grok/OpenRouter/Mistral/Ollama，均支持工具调用
- agent 循环带 7 类生命周期 hooks 与内置工具集（Read/Write/Edit/Glob/Grep/Bash 等）
- 会话持久化、流式回调、markdown 技能自动发现、OpenTelemetry 追踪
- experimental 包：对话压缩、子 agent、Docker/Seatbelt 沙箱、MCP 客户端、CLI

## 适用场景

- 为后端 Go 服务添加 LLM 能力或构建 agentic CLI
- 在 workflow 编排器中运行带工具调用的 agent
- 通过 MCP 与自定义工具扩展 agent 能力

## 场景标签

`Agent 框架` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: Dive is a foundational Go library for building AI agents and LLM-powered applications.
> L83: Anthropic, OpenAI, Google, Grok, OpenRouter, Mistral, Ollama. All support

## 星数曲线

```mermaid
xychart-beta
    title "deepnoodle-ai/dive 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-06", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-31"]
    y-axis "stars" 131 --> 134
    line [133, 132, 133, 132, 133, 133]
```

2026-12-02 133 → 2026-12-31 133（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `38ad3ddd122c` · [字段定义](../../DATASET.md)*
