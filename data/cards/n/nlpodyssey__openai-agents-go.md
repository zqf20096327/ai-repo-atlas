# nlpodyssey/openai-agents-go

⭐ 280 · Go · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/nlpodyssey/openai-agents-go) · 个人维护

**Go 版多 Agent 工作流框架，供 Go 开发者构建 LLM 智能体应用**

OpenAI Agents Python SDK 的 Go 语言移植，目标是在行为与 API 上尽量贴近原实现。核心概念包括 Agent（LLM 配置指令、工具、护栏与移交）、Handoffs（代理间控制权转移）与 Guardrails（输入输出校验），并提供带 MaxTurns 限制的代理循环与结构化输出机制。SDK 与具体模型提供商解耦，支持 OpenAI Responses 和 Chat Completions API 及其他 LLM；示例目录覆盖流式输出、MCP 服务器/客户端、语音响应、会话记忆等场景。需 Go 1.26.0 及以上。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Handoffs 机制实现多 Agent 间控制权转移
- 带 MaxTurns 参数的代理循环与结构化最终输出
- 支持 OpenAI Responses/Chat Completions API 及其他 LLM
- 示例覆盖 MCP、语音、会话记忆、自定义模型提供商

## 适用场景

- 用 Go 构建多 Agent 协作工作流
- 为代理接入自定义模型提供商与代理网关
- 构建带持久会话记忆的交互式研究/客服机器人

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: The OpenAI Agents SDK is a lightweight yet powerful framework for building
> L5: and Chat Completions APIs, as well as other LLMs.
> L14: 1. **Agents**: LLMs configured with instructions, tools, guardrails, and handoffs

## 星数曲线

```mermaid
xychart-beta
    title "nlpodyssey/openai-agents-go 星数(近 9 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-19", "2026-11-27", "2026-11-30", "2026-12-03", "2026-12-05"]
    y-axis "stars" 272 --> 281
    line [274, 273, 277, 278, 279, 278, 279, 280, 280]
```

2026-11-02 274 → 2026-12-05 280（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `3fcb84d3e94a` · [字段定义](../../DATASET.md)*
