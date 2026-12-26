# SkardiLabs/skardi

⭐ 115 · Rust · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/SkardiLabs/skardi) · [官网](https://skardi.ai) · 组织维护

**给 AI agent 用的自改进上下文框架：记录查询意图并沉淀为工具**

用 Rust 编写的开源上下文框架：agent 通过统一 SQL 入口跨源查询，并随查询声明 purpose/session/task 等意图元数据；框架把每次询问写入审计账本（SQLite 或 Postgres），将反复出现的查询提升为命名 pipeline、把反复出现的意图提升为 routine，并以 shell、REST、MCP 双传输多种绑定暴露给宿主。提供四个 Agent Skills（auto-context、retrieval、graph-source、graph-rag），支持 Claude Code、Codex、Cursor 等宿主安装。README 标注处于 Beta 阶段，API 可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 意图随查询显式声明并记录到审计账本， recurring 查询可提升为可审查的 pipeline YAML
- 一套 pipeline 定义多绑定输出：shell、REST、MCP（stdio 与流式 HTTP）
- 四个 Agent Skills：auto-context 混合检索（vector+FTS+RRF）、retrieval、graph-source、graph-rag
- access_mode 按 source 门控 DML，DDL 一律拒绝，字面量不进日志

## 适用场景

- 让 agent 跨 Postgres、S3 上的 Parquet、SaaS API 做联邦查询
- 把 agent 反复手写的查询自动沉淀成可复用工具
- 通过 MCP 把自有数据源接入 Claude Code、Cursor 等编码 agent

## 场景标签

`RAG` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L30: guessed wrong. Skardi inverts that. The agent gets one general way in, and the
> L33:  The loop — ① Observe: the agent asks anything, in SQL, and declares why (POST /query + ai_context → audit ledger).
> L164: Four skills. `auto-context`

## 星数曲线

```mermaid
xychart-beta
    title "SkardiLabs/skardi 星数(近 6 点)"
    x-axis ["2026-11-19", "2026-11-23", "2026-12-17", "2026-12-22", "2026-12-24", "2026-12-26"]
    y-axis "stars" 110 --> 116
    line [111, 112, 113, 114, 115, 115]
```

2026-11-19 111 → 2026-12-26 115（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `082ce314eab9` · [字段定义](../../DATASET.md)*
