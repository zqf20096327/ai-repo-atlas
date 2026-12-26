# inference-gateway/adk

⭐ 27 · Go · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/inference-gateway/adk) · 组织维护

**Go 库：按 A2A 协议构建可互操作的 AI agent**

A2A ADK 是一个 Go 语言库，用于实现 Agent-to-Agent（A2A）协议的 agent。提供 A2A JSON-RPC 服务端与客户端接口、agent card 元数据、流式/后台任务处理、工具与回调钩子、OIDC/OAuth2 认证、Redis/内存存储后端、文件工件（文件系统与 S3 兼容 RustFS）、OpenTelemetry 可观测性等组件。面向需要在 Go 中构建 agent 服务并跨系统协作、委派任务的开发者。README 标注项目处于早期阶段，API 可能出现破坏性变更，生产环境需固定版本。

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

- 完整实现 A2A 协议，提供统一 JSON-RPC 接口的 agent 通信
- 接入多家 LLM 提供商，含流式响应与自定义工具集成
- MCP 客户端可连接 MCP 服务器并通过 selector 暴露工具
- 内置 OIDC/OAuth2 认证、任务暂停/恢复与推送通知（webhook）

## 适用场景

- 用 Go 构建 A2A 协议兼容的 agent 服务端
- 让多个 agent 跨系统协作、委派任务并共享能力
- 为 agent 服务接入流式输出、认证与可观测性组件
- 连接 MCP 服务器并把其工具暴露给 agent

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L29: The **A2A ADK (Agent Development Kit)** is a Go library that simplifies building Agent-to-Agent (A2A) protocol comp
> L86: - 🤖 **A2A Protocol Compliance**: Full implementation of the Agent-to-Agent communication standard

## 星数曲线

```mermaid
xychart-beta
    title "inference-gateway/adk 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 26 --> 28
    line [27, 27]
```

2026-11-27 27 → 2026-12-26 27（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `e32844c7d2c7` · [字段定义](../../DATASET.md)*
