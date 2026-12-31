# avivsinai/langfuse-mcp

⭐ 112 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/avivsinai/langfuse-mcp) · [官网](https://github.com/avivsinai/langfuse-mcp) · 个人维护

**让 AI agent 查询 Langfuse 追踪数据的本地 MCP 服务器**

面向 Langfuse 的本地 MCP 服务器与配套 skill：将 traces、sessions、exceptions 等 48 个工具暴露给 Claude Code、Codex、Cursor 等 MCP 客户端，供 agent 进行追踪调试、异常分诊、延迟分析与 prompt/dataset 管理。通过 uvx 安装，凭 Langfuse API key 连接 Langfuse Cloud 或自托管实例（支持 3.x 特定版本，2.x 不支持）。提供只读模式、工具组按需加载、多项目 profile 与 HTTP 共享服务器部署方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 48 个工具覆盖 traces/observations/sessions/exceptions/prompts/datasets/metrics 等 11 类
- 路由决策查询工具与紧凑输出、文件转储模式控制 token 消耗
- 只读模式可禁用全部写操作
- 支持多项目 profile（TOML）与按 Authorization header 区分项目的 HTTP 共享部署

## 适用场景

- 在 Claude Code 里让 agent 查找并分析最近的异常 trace
- 用自然语言询问某用户会话为何缓慢
- 按工具组按需加载，降低客户端 token 开销
- 只读模式接入，避免 agent 误写生产数据

## 场景标签

 · 领域:LLM 基础设施/可观测性

## 证据(README 行号)

> L12: Local MCP server and skill for Langfuse. Debug traces, sessions, and exceptions from Claude Code, Codex, Cursor, or
> L16: Use this for local debug: first-class traces, sessions, and exceptions; route-decision tools; compact / file-dump o
> L123: ## Tools (48 total)

## 星数曲线

```mermaid
xychart-beta
    title "avivsinai/langfuse-mcp 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 111 --> 113
    line [112, 112]
```

2026-12-02 112 → 2026-12-31 112（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `5d29160eb79d` · [字段定义](../../DATASET.md)*
