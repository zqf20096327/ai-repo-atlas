# nshkrdotcom/claude_agent_sdk

⭐ 38 · Elixir · MIT · 推送 2026-12-18 · [GitHub](https://github.com/nshkrdotcom/claude_agent_sdk) · 个人维护

**Elixir 开发者接入 Claude Code CLI 的 SDK，提供流式消息处理**

面向 Elixir/Erlang VM 的 Claude Agent SDK，以 Claude Code CLI 为权威运行时契约，追求与官方 Python SDK 的高对等。支持流式响应、生命周期 hooks、权限控制、SDK 内 MCP 工具执行，以及 AWS Bedrock/Google Vertex/Ollama 后端。自身不捆绑 CLI，需单独安装 Node.js 版 Claude Code CLI（最低 2.1.0）；要求 Elixir 1.19+，依赖 cli_subprocess_core 共享核心处理查询/流式通道与模型注册。MIT 许可。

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

- 流式消息处理与子代理事件溯源（parent_tool_use_id）
- hooks、权限回调、SDK MCP 路由等 Claude 原生控制能力
- 支持 AWS Bedrock、Google Vertex AI、Ollama 后端切换
- 三种认证路径：OAuth Token、API Key、CLI 登录

## 适用场景

- 用 Elixir 构建带实时流式输出的 AI 编码助手
- 搭建带自定义权限策略的自动化代码审查流水线
- 构建基于 MCP 的工具增强应用
- 构建逐字输出的交互式聊天界面

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: # Claude Agent SDK for Elixir
> L10: An Elixir SDK aiming for high parity with the official claude-agent-sdk-python while treating the Claude Code CLI a
> L178: ```elixir

## 星数曲线

```mermaid
xychart-beta
    title "nshkrdotcom/claude_agent_sdk 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-12-02", "2026-12-15", "2026-12-24"]
    y-axis "stars" 36 --> 40
    line [37, 38, 39, 38, 38]
```

2026-11-25 37 → 2026-12-24 38（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `efe7b91a88b0` · [字段定义](../../DATASET.md)*
