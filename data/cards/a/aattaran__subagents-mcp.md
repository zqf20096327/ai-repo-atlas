# aattaran/subagents-mcp

⭐ 11 · JavaScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/aattaran/subagents-mcp) · [官网](https://glama.ai/mcp/servers/aattaran/subagents-mcp) · 个人维护

**把多个订阅 CLI 与本地 Ollama 模型经 MCP 接入 Claude Code/claude.ai**

一个 MCP 服务器：将本地已登录订阅的 CLI（Kimi Code、Antigravity/Gemini CLI、Codex、Claude）与本地 Ollama 模型暴露为可在 Claude Code、claude.ai 及其他 MCP 客户端中调用的子代理，按会话恢复多轮对话。机制上通过 spawn 前剥离所有 API key 环境变量、空目录沙箱、CLI 级工具锁定（plan/read-only 模式）保证零 API 计费与只读执行；内置单用户 OAuth 2.1 服务器支持 claude.ai Custom Connector，另提供 stdio、Bearer Token HTTP 与本地模型槽位代理模式。前置条件是各 CLI 的订阅登录或本地 Ollama，Node.js 运行，未声明 Docker 部署方式（仅测试用）。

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

- 经 MCP（stdio/Streamable HTTP）在 Claude Code 与 claude.ai 中调用 DeepSeek/Qwen/GLM/Kimi/Gemini/Codex/Claude
- spawn 前剥离全部 API key 环境变量，零 API 计费
- 内置单用户 OAuth 2.1 服务器（PKCE、refresh token 轮换），支持 claude.ai Web/Desktop/Mobile
- 多轮会话恢复（conversation_id）与 Claude Code /agents 预设

## 适用场景

- 已有多个 AI 订阅，想在 Claude Code 里并行调用其他订阅模型而不付 API 费
- 在 claude.ai 网页/手机端接入本地 Ollama 模型与其他订阅 CLI
- 将 Claude Code 的闲置模型槽位代理到 Gemini/Codex 订阅

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L12: Pay-per-token API proxies get expensive fast when you already pay for monthly AI subscriptions or run open-weight m
> L29: Claude Code / Cursor / Antigravity / claude.ai (MCP client)

## 星数曲线

```mermaid
xychart-beta
    title "aattaran/subagents-mcp 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-25", "2026-12-31", "2027-01-02"]
    y-axis "stars" 4 --> 12
    line [5, 6, 7, 8, 9, 10, 11, 11]
```

2026-12-04 5 → 2027-01-02 11（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `3fd1edd06e2d` · [字段定义](../../DATASET.md)*
