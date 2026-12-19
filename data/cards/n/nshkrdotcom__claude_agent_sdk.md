# nshkrdotcom/claude_agent_sdk

⭐ 38 · Elixir · MIT · 推送 2026-12-18 · [GitHub](https://github.com/nshkrdotcom/claude_agent_sdk) · 组织维护

**Elixir 开发者的 Claude Code CLI SDK，提供流式消息处理**

面向 Elixir/Erlang VM 生态的第三方 SDK，以 Claude Code CLI 为运行时契约，提供流式响应、生命周期钩子、权限控制与经 MCP 的进程内工具执行，目标与官方 Python SDK 保持高对等。需单独安装 Claude Code CLI（依赖 Node.js）方可运行。支持三种认证方式（OAuth/环境变量 API Key/CLI 登录），并可切换 AWS Bedrock 与 Google Vertex AI 后端；还支持通过注入 Anthropic 兼容环境变量使用 Ollama 作为传输后端。SDK 本身不默认模型策略，由共享核心 cli_subprocess_core 管理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 Claude Code CLI 为权威运行时契约的 Elixir SDK，对齐官方 Python SDK
- 流式响应、生命周期钩子、权限回调与 SDK MCP 路由等 Claude 原生控制
- 支持 Anthropic API、AWS Bedrock、Google Vertex AI 后端及 Ollama 传输
- 三种认证方式（OAuth / API Key / CLI 登录）与 governed 模式

## 适用场景

- 在 Elixir 应用中构建带实时流式输出的 AI 编码助手
- 搭建多 agent 工作流与工具增强的 MCP 应用
- 在企业 CI 中通过环境变量认证调用 Claude Code CLI
- 通过 Bedrock/Vertex 云端后端访问模型

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L10: An Elixir SDK aiming for high parity with the official claude-agent-sdk-python while treating the Claude Code CLI a
> L12: > **Note:** This SDK does not bundle the Claude Code CLI. You must install it separately (see Prerequisites).
> L173: Claude Agent SDK 0.21.2 requires Elixir 1.19 or later and

## 星数曲线

```mermaid
xychart-beta
    title "nshkrdotcom/claude_agent_sdk 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-27", "2026-12-02", "2026-12-15", "2026-12-19"]
    y-axis "stars" 36 --> 40
    line [37, 38, 39, 38, 38]
```

2026-11-20 37 → 2026-12-19 38（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `b310835fe1f1` · [字段定义](../../DATASET.md)*
