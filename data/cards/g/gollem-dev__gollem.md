# gollem-dev/gollem

⭐ 203 · Go · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/gollem-dev/gollem) · 组织维护

**Go 开发者的 LLM Agent 应用框架，内置工具与 MCP**

面向 Go 开发者的 LLM 应用框架：统一接口调用 Gemini、Claude、OpenAI、Ollama 等服务，提供文本生成、流式输出与嵌入向量生成；内置 Agent 框架支持自定义工具与 MCP 服务器接入、会话与历史管理、历史压缩、中间件、ReAct/Plan & Execute 等执行策略、OpenTelemetry 追踪。支持多模态输入（图片/PDF）、服务端 Web 搜索与 JSON Schema 结构化输出。安装通过 go get，采用 Apache 2.0 许可。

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

- 统一接口接入 Gemini/Claude/OpenAI/Ollama，含生成、流式与嵌入
- 通过 MCP 服务器与自定义工具构建 Agent，自动会话管理
- 可移植会话历史与自动历史压缩，适配无状态/分布式应用
- 中间件系统与可插拔追踪后端（内存、OpenTelemetry）

## 适用场景

- 用 Go 构建带工具调用的对话式 Agent
- 为团队已有 LLM 服务抽象统一调用接口
- 在分布式服务中持久化与恢复会话历史
- 接入 MCP 服务器扩展工具能力

## 场景标签

`Agent 框架` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L9: - **Framework for building agentic applications** of LLMs with
> L10:  - Tools by MCP (Model Context Protocol) server and your built-in tools
> L16: ## Supported LLMs

## 星数曲线

```mermaid
xychart-beta
    title "gollem-dev/gollem 星数(近 5 点)"
    x-axis ["2026-11-10", "2026-11-25", "2026-12-02", "2026-12-07", "2026-12-09"]
    y-axis "stars" 200 --> 204
    line [203, 202, 201, 203, 203]
```

2026-11-10 203 → 2026-12-09 203（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `a6247456fe5d` · [字段定义](../../DATASET.md)*
