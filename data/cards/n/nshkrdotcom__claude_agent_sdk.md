# nshkrdotcom/claude_agent_sdk

⭐ 39 · Elixir · MIT · 推送 2026-11-26 · [GitHub](https://github.com/nshkrdotcom/claude_agent_sdk) · 个人维护

**给 Elixir 开发者接入 Claude Code CLI 的 SDK**

面向 Elixir/Erlang (BEAM) 生态的 SDK，将 Claude Code CLI 作为运行时契约，声称对标官方 claude-agent-sdk-python。以 Hex 包形式通过 mix.exs 安装；不捆绑 CLI，需另行以 npm 安装 Claude Code CLI（依赖 Node.js）。提供流式消息处理、生命周期 hooks、权限回调、SDK MCP 路由与 query/Streaming/Client 三层 API；认证支持 API key、OAuth token、CLI 登录三种方式；后端支持 Anthropic 直连及 AWS Bedrock、Google Vertex、Ollama 环境变量接入。MIT 许可。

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

- 以 Claude Code CLI 为权威运行时，流式消息处理与会话管理
- 生命周期 hooks、权限回调与 SDK MCP 工具执行
- 支持 AWS Bedrock、Google Vertex 云后端及 Ollama 本地后端
- query/Streaming/Client 三层 API：批量查询、实时输出、多轮控制

## 适用场景

- 在 Elixir 应用中构建流式输出的 AI 编码助手
- 编排多 agent 工作流与工具增强应用
- 以自定义权限策略构建自动化代码审查管线

## 场景标签

`Agent 框架` `多智能体` `编码 Agent` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L10: An Elixir SDK aiming for high parity with the official claude-agent-sdk-python while treating the Claude Code CLI a
> L12: > **Note:** This SDK does not bundle the Claude Code CLI. You must install it separately (see Prerequisites).
> L194: Install the Claude Code CLI (requires Node.js):

## 星数曲线

```mermaid
xychart-beta
    title "nshkrdotcom/claude_agent_sdk 星数(近 5 点)"
    x-axis ["2026-11-10", "2026-11-13", "2026-11-27", "2026-12-02", "2026-12-09"]
    y-axis "stars" 35 --> 40
    line [36, 37, 38, 39, 39]
```

2026-11-10 36 → 2026-12-09 39（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `2e2beb1be0dd` · [字段定义](../../DATASET.md)*
