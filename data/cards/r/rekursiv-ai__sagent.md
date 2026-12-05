# rekursiv-ai/sagent

⭐ 149 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/rekursiv-ai/sagent) · [官网](https://rekursiv.ai) · 组织维护

**面向开发者的多提供商 coding-agent CLI 与强类型 Python 库**

sagent 同时提供命令行工具与可导入的 Python 库，用于构建与运行编码 agent。核心机制包括：异步运行时（长任务自动后台化）、会话中热切换模型/提供商、跨提供商统一成本追踪与预算上限、递归 agent 生成与点对点 AgentSend 消息（协调呈树状）、MCP 工具接入（兼容 Claude Code/Cursor 的配置文件）、自托管 HuggingFace 模型与 llama-server 子进程两种本地路径。需 Python 3.12+，通过 uv 安装运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一 Agent 类同时驱动 CLI、应用代码与递归子 agent
- 支持 Anthropic/OpenAI/Google/Moonshot/DashScope/MiniMax 及 OpenAI 兼容端点等多提供商
- 递归 agent 消息：任何 agent 可 spawn 并与任意对等节点通信
- MCP 工具管理，兼容既有 Claude Code/Cursor 配置

## 适用场景

- 在终端里用统一的 CLI 跨多家模型提供商运行编码 agent
- 把 agent 作为 Python 库嵌入自己的应用并做单元测试
- 用多 agent 树状协作拆分并协调长任务
- 通过 MCP 服务器为 agent 扩展工具能力

## 场景标签

`编码 Agent` `多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9: A coding-agent CLI and strongly-typed Python library -- self-mutating, hot-swapping, multi-provider, with async tool
> L59:  - Anthropic, OpenAI, Google, Moonshot, DashScope, MiniMax, OpenAI-compatible endpoints, self-hosted HuggingFace mo
> L213: Sagent calls the tools of MCP servers. Manage them with `sagent mcp`, which

## 星数曲线

```mermaid
xychart-beta
    title "rekursiv-ai/sagent 星数(近 6 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-10", "2026-11-12", "2026-12-04", "2026-12-05"]
    y-axis "stars" 77 --> 155
    line [83, 84, 83, 84, 85, 149]
```

2026-11-02 83 → 2026-12-05 149（+66）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `ba9182ddff0b` · [字段定义](../../DATASET.md)*
