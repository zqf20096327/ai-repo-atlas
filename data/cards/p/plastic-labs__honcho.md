# plastic-labs/honcho

⭐ 8,547 · Python · AGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/plastic-labs/honcho) · [官网](https://honcho.dev/docs) · 组织维护

**为有状态 AI agent 提供记忆基础设施的库与服务**

Honcho 提供消息存储、后台推理与查询三层能力：把会话、事件、文档存为消息，后台构建每个 peer（人或 AI）的表示，再通过 chat、search（BM25+向量混合）、representation、context 等 API 查询并注入任意 LLM 调用。提供托管服务（api.honcho.dev）、本地 CLI 栈（honcho start，含 API+deriver+Postgres+Redis）与自托管 FastAPI 三种运行方式，配有 Python/TypeScript SDK 及面向 Claude Code、Cursor 等编码 agent 的一键插件安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Peer 中心模型：以人类用户与 AI agent 为一等实体，支持多参与会话与跨 peer 建模
- 后台异步推理提取结论，暴露 chat/representation/search/conclusions 查询 API
- 三种部署路径：托管服务、honcho start 本地 Docker 栈、自托管 FastAPI
- 为 Claude Code、Codex、Cursor、OpenClaw 等提供 MCP 与插件集成，共享一份配置

## 适用场景

- 给编码 agent 加持久记忆，多个工具共享同一份记忆
- 为自研产品接入用户与 agent 的长期画像与会话上下文
- 构建多 agent 多人协作会话的记忆与查询层
- 本地运行记忆栈做自托管部署

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L11: **Honcho is memory infrastructure for building stateful agents that understand changing people, agents, groups, pro
> L13: Store messages and events, let Honcho reason in the background, then query peer representations, session context, s
> L44: 2. **Reason** — Honcho processes the queue in the background and updates peer representations.

## 星数曲线

```mermaid
xychart-beta
    title "plastic-labs/honcho 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 8152 --> 8568
    line [8186, 8200, 8209, 8222, 8235, 8251, 8279, 8304, 8315, 8323, 8329, 8351, 8370, 8383, 8393, 8397, 8403, 8421, 8448, 8458, 8469, 8477, 8491, 8502, 8510, 8534]
```

2026-11-19 8,186 → 2026-12-18 8,534（+348）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `096959d8dc26` · [字段定义](../../DATASET.md)*
