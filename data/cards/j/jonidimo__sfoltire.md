# jonidimo/sfoltire

⭐ 43 · Rust · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/jonidimo/sfoltire) · [官网](https://jonidimo.github.io/sfoltire/) · 个人维护 · 中文 README

**本地运行的上下文网关：为编码 Agent 提供离线记忆**

用 Rust 编写的 HTTP 上下文网关，基于 PostgreSQL 17 与 pgvector，提供四路混合 RAG、上下文压缩（EOQ 折叠）与双时态 Truth Ledger，目标是在单张消费级 GPU 上延长长会话，避免 KV-cache 超限导致的 HTTP 400。以 OpenAI/Anthropic 兼容端点与 MCP 接口暴露，编码代理将其作为上游接入。Windows 提供一键安装脚本与便携式 PostgreSQL，Linux/macOS 用 docker compose 或安装脚本。后台嵌入队列在单进程内运行，多副本需外部队列。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四路混合检索：pgvector HNSW、pg_trgm、原生 FTS、递归 SQL CTE
- OpenAI Chat/Responses、Anthropic Messages、Streamable HTTP MCP 多协议端点
- Windows 一行安装自带用户态便携 PostgreSQL 17 + 预编译 pgvector，无需管理员权限
- 默认嵌入器为 Harrier-OSS-0.6B ONNX INT8 多架构镜像（约 373 MB 权重）

## 适用场景

- 在本地 GPU 上跑编码 Agent 的长会话，绕开 KV-cache 上下文上限
- 让 Claude Code、Codex CLI、Cursor 等工具接入本地记忆与压缩网关
- 为 Agent 会话建立可审计的事实账本与软撤销

## 场景标签

`RAG` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: A 100% offline Rust **Context Gateway**, **4-Leg Hybrid RAG**, and **Bi-Temporal Truth Ledger v2.1** built on Postgr
> L85: - OpenAI Chat: `http://127.0.0.1:8083/v1` (or project-scoped `http://127.0.0.1:8083/p/<slug>/v1`, upstream-routed `
> L92:         └──► sfoltire :8083  (context gateway · DBSF RAG · EOQ ReFold · Truth Ledger v2.1 · /mcp)

## 星数曲线

```mermaid
xychart-beta
    title "jonidimo/sfoltire 星数(近 7 点)"
    x-axis ["2026-12-19", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 0 --> 48
    line [4, 27, 35, 41, 44, 43, 43]
```

2026-12-19 4 → 2026-12-31 43（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `7491424574f0` · [字段定义](../../DATASET.md)*
