# Blivius/dispach

⭐ 5 · TypeScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/Blivius/dispach) · [官网](https://dispach.blivius.com) · 组织维护

**自托管 agent 运行时：产品经 HTTP 调用带记忆/工具/审批的 agent**

Dispach 是开源（Apache-2.0）、自托管的 agent 运行时服务器，后端经 HTTP/SSE/WS 调用：每个用户或团队拥有独立记忆、对话与作用域 API key，可在不重启的情况下经 HTTP 实时创建 agent。工具（Shell、文件、web 搜索、MCP、Composio）由策略引擎限制并支持人工审批；回复在客户端断开后仍继续运行并可按 turnId 重连续接。记忆用 SQLite FTS5 而非嵌入，含 5 级渐进式上下文压缩与调度。安装提供 Docker 镜像、npm、Homebrew、安装脚本，均运行于 Node。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 94 个 OpenAPI 3.1 端点的 HTTP/SSE/WS 服务，回复脱离连接后可按 turnId 重连
- 工具策略引擎：Shell、文件、web 搜索、远程 MCP、Composio，风险调用前请求人工审批
- SQLite FTS5 记忆与 5 级渐进式上下文压缩，无嵌入服务依赖
- Telegram/WhatsApp/Slack/Teams 渠道接入，支持调度、子代理与代理间交接

## 适用场景

- 在自家产品后端嵌入带独立记忆与权限限制的 agent
- 需要客户端断开后仍能完成并取回回复的长任务
- 通过 Telegram/Slack 等渠道向用户交付 agent 对话

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L8: Open source and self-hosted: one API for agents with memory, tools, schedules, channels, and approvals, on any OpenA
> L171: Anything outside those four is a plugin, not core. Dispach is not an orchestration graph,
> L199: |**Models**|Any OpenAI-compatible endpoint, AWS Bedrock through a pluggable transport, fallback models, vision inp

## 星数曲线

```mermaid
xychart-beta
    title "Blivius/dispach 星数(近 4 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-16", "2026-12-24"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-12 3 → 2026-12-24 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `354b43f77684` · [字段定义](../../DATASET.md)*
