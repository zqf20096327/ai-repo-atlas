# deepset-ai/hayhooks

⭐ 159 · Python · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/deepset-ai/hayhooks) · [官网](https://deepset-ai.github.io/hayhooks/) · 组织维护

**把 Haystack 管道与 Agent 部署为 API 和 MCP 工具的服务器**

Hayhooks 是面向 Haystack 用户的部署运行时：为管道和 Agent 提供 REST 端点（含 OpenAPI 文档、文件上传）、OpenAI 兼容的流式 Chat Completions/Responses 接口、MCP 服务器和 A2A 协议暴露。内置基于 Redis 检查点的持久化执行，支持人工审批、失败重试与重启恢复；提供终端聊天、终端仪表盘以及导出到 OpenTelemetry 的追踪。使用方式为编写 PipelineWrapper 并部署；要求 Python 3.10–3.14，示例需 OpenAI API key。由 deepset 团队维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- REST、OpenAI 兼容 Chat、MCP、A2A 四类接口暴露管道与 Agent
- 基于 Redis 的持久化执行：检查点、人工审批、重启恢复
- 终端仪表盘查看部署、执行与组件级追踪，可导出 OpenTelemetry spans
- 可嵌入任意 FastAPI 应用

## 适用场景

- 把 Haystack 管道发布为带校验的 REST API 供应用调用
- 让 Cursor、Claude Desktop 等 MCP 客户端调用部署的 Agent
- 长时运行工作流需要人工审批和重启后恢复
- 通过 Open WebUI 与部署的 Agent 聊天

## 场景标签

 · 领域:LLM 基础设施/模型服务部署

## 证据(README 行号)

> L3: **Serve Haystack pipelines and agents as APIs.**
> L5: REST APIs, OpenAI-compatible chat, MCP tools, and A2A agents, with durable execution and built-in tracing.
> L22: - **Durable execution.** Checkpoint long-running work in Redis, wait for human approval, retry failures, and recove

## 星数曲线

```mermaid
xychart-beta
    title "deepset-ai/hayhooks 星数(近 6 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-27", "2026-11-29", "2026-12-04", "2026-12-18"]
    y-axis "stars" 154 --> 160
    line [155, 156, 157, 158, 159, 159]
```

2026-11-19 155 → 2026-12-18 159（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `a89a46f221fc` · [字段定义](../../DATASET.md)*
