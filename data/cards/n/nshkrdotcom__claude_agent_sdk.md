# nshkrdotcom/claude_agent_sdk

⭐ 38 · Elixir · MIT · 推送 2026-12-26 · [GitHub](https://github.com/nshkrdotcom/claude_agent_sdk) · 组织维护

**Elixir 版 Claude Agent SDK：让 BEAM 开发者以编程方式驱动 Claude Code**

面向 Elixir 开发者的 SDK，通过子进程方式访问 Claude Code CLI，与其官方 Python SDK 对齐，并以 CLI 协议为权威契约。提供流式消息处理、query/Streaming/Client 三层 API、12 个生命周期钩子、权限回调与经 MCP 的进程内工具执行。支持 Ollama 后端、AWS Bedrock 与 Google Vertex AI 认证通道，含受管启动模式与任务监督。不自带 CLI，需单独安装 Node.js 版 Claude Code，要求 Elixir 1.19+。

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

- query/Streaming/Client 三层 API，覆盖批处理、打字机式流式与多轮 Agent 场景
- 支持全部 12 个 Python SDK 钩子事件与权限回调、SDK MCP 路由
- 三种认证方式（OAuth Token / API Key / CLI 登录）及 AWS Bedrock、Google Vertex AI 通道
- 以 Claude CLI 线协议为权威契约，兼容最低 CLI 2.1.0

## 适用场景

- 在 Elixir/Erlang 技术栈中构建流式输出的 AI 编程助手
- 为自动化代码评审流水线接入 Claude 并自定义权限策略
- 用 MCP 构建带工具调用能力的多 Agent 工作流
- 在 BEAM 生产环境中以监督进程方式运行 Agent 回调

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L14: An Elixir SDK aiming for high parity with the official claude-agent-sdk-python while treating the Claude Code CLI a
> L16: > **Note:** This SDK does not bundle the Claude Code CLI. You must install it separately (see Prerequisites).

## 星数曲线

```mermaid
xychart-beta
    title "nshkrdotcom/claude_agent_sdk 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-15", "2026-12-30"]
    y-axis "stars" 37 --> 40
    line [38, 39, 38, 38]
```

2026-12-01 38 → 2026-12-30 38（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `6b5ba45ff739` · [字段定义](../../DATASET.md)*
