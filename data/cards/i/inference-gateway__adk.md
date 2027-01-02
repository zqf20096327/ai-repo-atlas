# inference-gateway/adk

⭐ 27 · Go · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/inference-gateway/adk) · 组织维护

**Go 语言的 A2A 协议 agent 开发工具包**

供 Go 开发者使用的 Agent Development Kit 库，用于构建兼容 Agent-to-Agent（A2A）协议的 agent。A2A 是 agent 间通过统一 JSON-RPC 接口通信、委托任务、流式响应、OIDC/OAuth2 认证与 agent 卡片能力发现的标准协议。该库提供 A2AServer/Builder、任务处理器接口、AgentBuilder、A2AClient 等核心组件，支持多 LLM 提供商接入、MCP 客户端、回调钩子、文件工件（文件系统/S3 兼容存储）、Redis/内存存储后端、推送通知与任务暂停恢复，并通过 OpenTelemetry 提供可观测性。项目处于早期阶段，API 可能出现破坏性变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- A2A 协议完整实现：JSON-RPC 方法覆盖 SendMessage、CancelTask、ListTasks、推送通知配置等
- 多 LLM 提供商接入（Anthropic、DeepSeek、Groq、Ollama、llama.cpp 等）
- MCP 客户端支持，通过选择器将 MCP 服务器工具暴露给 agent
- 内置 OIDC/OAuth2 认证、TLS、OpenTelemetry 可观测性与 Redis 存储扩展

## 适用场景

- 用 Go 构建可与其他 agent 协作、互操作的 A2A 服务
- 搭建带流式输出与任务状态管理的 LLM agent 服务器
- 将 MCP 服务器工具接入 A2A agent 体系
- 需要企业级认证、TLS 与监控的 agent 部署

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L29: The **A2A ADK (Agent Development Kit)** is a Go library that simplifies building Agent-to-Agent (A2A) protocol comp
> L86: - 🤖 **A2A Protocol Compliance**: Full implementation of the Agent-to-Agent communication standard
> L29: The **A2A ADK (Agent Development Kit)** is a Go library that simplifies building Agent-to-Agent (A2A) protocol comp

## 星数曲线

```mermaid
xychart-beta
    title "inference-gateway/adk 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 26 --> 28
    line [27, 27]
```

2026-12-04 27 → 2027-01-02 27（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `448f6141d650` · [字段定义](../../DATASET.md)*
