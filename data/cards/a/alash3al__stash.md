# alash3al/stash

⭐ 771 · Go · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/alash3al/stash) · [官网](https://usestash.io) · 个人维护

**给 AI agent 提供持久记忆层的自托管服务，含 MCP 服务器**

基于 Postgres + pgvector 的 agent 记忆层，以单个二进制/容器自托管运行，通过 MCP SSE 接口对外提供服务。将对话观察存储为 episodes、事实与工作上下文，用 9 阶段后台整合流水线生成事实、关系、模式与目标追踪等结构化知识。需要一个 embeddings 模型和一个 chat 推理模型（OpenAI 兼容接口或本地 Ollama）。另有不含本仓库代码的托管版 Stash Cloud。Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 MCP over SSE 服务任意兼容客户端（Claude Desktop/Cursor/Windsurf 等）
- 9 阶段后台整合流水线：事实、关系、因果、模式、矛盾、目标追踪
- 支持 OpenAI 兼容 API 与本地 Ollama 全离线部署
- docker compose 一条命令启动 Postgres+pgvector、迁移与 MCP 服务

## 适用场景

- 让 agent 跨会话记住事实与偏好，无需每次重述背景
- 为多个 MCP 客户端提供统一的自托管记忆后端
- 完全离线环境下用 Ollama 自建私有记忆层

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: Every LLM starts every conversation from zero. Stash gives your agent persistent memory — it remembers, recalls, con
> L63: After `docker compose up`, Stash exposes an MCP server over SSE at:
> L109: A 9-stage consolidation pipeline turns raw observations into structured knowledge — facts, relationships, causal l

## 星数曲线

```mermaid
xychart-beta
    title "alash3al/stash 星数(近 11 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-25", "2026-11-30", "2026-12-02", "2026-12-03"]
    y-axis "stars" 769 --> 775
    line [770, 771, 770, 772, 773, 774, 772, 771, 772, 771, 771]
```

2026-10-31 770 → 2026-12-03 771（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `08f74c11b91c` · [字段定义](../../DATASET.md)*
