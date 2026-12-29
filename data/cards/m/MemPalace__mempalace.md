# MemPalace/mempalace

⭐ 61,162 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/MemPalace/mempalace) · [官网](http://mempalaceofficial.com/) · 组织维护

**本地优先的 AI 记忆库：为 agent 存取对话历史**

以逐字文本存储对话历史并通过语义检索取回的本地记忆系统，不做摘要或改写；索引按 people/projects（wings）、topics（rooms）分层可限定范围检索。默认后端 ChromaDB，另有 sqlite_exact、rust_exact、milvus、qdrant、pgvector 可插拔后端。以 CLI、MCP stdio 服务器与 Docker 镜像分发，可接入 Claude Code 等 MCP 客户端；提供四个 agent skills 引导安装。README 报告 LongMemEval R@5 原始检索 96.6%（无 LLM），并提供 LLM rerank 流水线。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.6 天,年发版 19,146 位贡献者
- 涨星:近 1 天 **+19**(自 20261016 起算)
- 安装:npm 包 `skills` 月下载 23,786,800
- 平台:LINUX / ANDROID · 协议:OPENAI-API / MCP / OLLAMA

## 能力要点

- 逐字存储+语义检索，原始模式无需 API key、云端或 LLM
- 可插拔检索后端：chroma/sqlite_exact/rust_exact/milvus/qdrant/pgvector
- MCP stdio 服务器与 Docker 多架构镜像（amd64+arm64），数据持久化于 /data
- 提供四个 agent skills（安装、recall、task、logstream 协调）

## 适用场景

- 为 Claude Code 等 agent 提供可持久化的长期记忆
- 本地化存储对话历史，数据不出机器
- 团队通过共享 hub 集中管理 agent 记忆
- 对检索结果用任意 LLM 做 rerank 提升召回

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L22: MemPalace stores your conversation history as verbatim text and retrieves
> L127: Wire it into an MCP client (e.g. Claude Code) as a stdio server. Mount
> L246: For Claude Code, Gemini CLI, Antigravity,

## 星数曲线

```mermaid
xychart-beta
    title "MemPalace/mempalace 星数(近 27 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 60716 --> 61202
    line [60756, 60766, 60793, 60802, 60813, 60831, 60849, 60870, 60892, 60904, 60915, 60927, 60931, 60945, 60953, 60982, 61013, 61036, 61049, 61065, 61085, 61119, 61132, 61145, 61151, 61162, 61162]
```

2026-11-30 60,756 → 2026-12-29 61,162（+406）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `1df59db16bc4` · [字段定义](../../DATASET.md)*
