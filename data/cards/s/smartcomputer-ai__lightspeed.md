# smartcomputer-ai/lightspeed

⭐ 291 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/smartcomputer-ai/lightspeed) · [官网](https://ls.bot/) · 组织维护

**在自有基础设施上持久运行数千个 AI agent 的 Rust 运行时**

面向运行/编排 AI agent 的开源运行时：agent 循环、上下文与历史以 Temporal 持久工作流形式执行，agent 在需要 shell 时才获得真实机器，单个 worker 可承载数百个 agent，崩溃或重启后继续运行。通过终端、HTTP 或 TypeScript/Python SDK 使用，支持文件工具、Web 搜索、MCP 服务器、定时与事件触发的 bot、子 agent 委派与凭据加密。快速启动需要 Docker、Node.js 24、Rust、protoc 与 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 会话以 Temporal 持久工作流运行，崩溃与部署后可恢复
- 支持 OpenAI/Anthropic 及 OpenRouter、DeepSeek、vLLM、Ollama 等兼容服务
- 按需连接机器或经 Incus 供给 VM，空闲机器暂停
- 提供 bot、子 agent、MCP 服务器与多租户隔离（Universes）

## 适用场景

- 在自有基础设施上批量运行长时间运行的 AI agent
- 让 agent 任务在崩溃或部署后不中断地继续
- 将 Codex 或 Claude Code 作为普通会话在受管机器上运行
- 用 bot 响应定时任务、webhook 与事件

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L11: Lightspeed is an open source runtime for AI agents that work for minutes or for
> L17: run as a durable workflow on Temporal. An agent gets a
> L78: |`harness/`|The agent loop, model clients, tools, and files|

## 星数曲线

```mermaid
xychart-beta
    title "smartcomputer-ai/lightspeed 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-30", "2027-01-02"]
    y-axis "stars" 279 --> 292
    line [280, 282, 283, 287, 288, 289, 290, 291, 291]
```

2026-12-04 280 → 2027-01-02 291（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `d5ea3ca0f321` · [字段定义](../../DATASET.md)*
