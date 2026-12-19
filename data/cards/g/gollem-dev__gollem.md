# gollem-dev/gollem

⭐ 203 · Go · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/gollem-dev/gollem) · 组织维护

**Go 的 LLM agentic 应用框架：统一接口接多家模型与 MCP 工具**

面向 Go 开发者的 LLM 应用框架：提供统一的 Generate/Stream/Embedding 接口接入 Gemini、Claude、OpenAI、Ollama 等服务；Agent 层内置会话管理、可移植对话历史、自动历史压缩、工具调用（自定义工具与 MCP）、中间件、ReAct/Plan & Execute 策略切换、OpenTelemetry 追踪及 JSON Schema 结构化输出。通过 go get 安装，Apache 2.0 许可。Decision API 为实验性功能，可能破坏性变更。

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

- 统一接口接入 Gemini/Claude/OpenAI/Ollama，含生成、流式与 embedding
- Agent 框架：会话管理、MCP 与自定义工具、中间件、可插拔策略（ReAct/Plan & Execute）
- 可移植对话历史与自动历史压缩，支持无状态/分布式应用
- JSON Schema 结构化输出与 OpenTelemetry 追踪

## 适用场景

- 用 Go 构建对话式 agent 并接入多家具名 LLM 服务
- 通过 MCP 或自定义工具扩展 agent 能力
- 在分布式服务间持久化与复用对话历史
- 需要结构化 JSON 输出的 LLM 调用

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L6: - **Common interface** to query prompt to Large Language Model (LLM) services
> L9: - **Framework for building agentic applications** of LLMs with
> L16: ## Supported LLMs

## 星数曲线

```mermaid
xychart-beta
    title "gollem-dev/gollem 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-25", "2026-12-02", "2026-12-07", "2026-12-19"]
    y-axis "stars" 200 --> 204
    line [203, 202, 201, 203, 203]
```

2026-11-20 203 → 2026-12-19 203（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `ff1258fae57f` · [字段定义](../../DATASET.md)*
