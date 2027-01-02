# MemPalace/mempalace

⭐ 61,227 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/MemPalace/mempalace) · [官网](http://mempalaceofficial.com/) · 组织维护

**给 AI 编码代理提供本地记忆存储与检索的 MCP 记忆系统**

将对话历史以逐字文本存储并用语义检索读取，不做摘要或改写；索引按 people/projects→wings、topics→rooms、原文→drawers 的层级组织，支持范围化检索。检索后端可插拔，默认 ChromaDB，另有 sqlite_exact、rust_exact、milvus、qdrant、pgvector 等 opt-in 后端。以 Python CLI、MCP stdio 服务器和 Docker 镜像分发，可通过 skills 让编码代理引导安装；默认嵌入模型首次调用需下载约 80 MB。长_memEval 仓库内可复现。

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

- 逐字存储会话历史，语义检索零 API 调用
- wings/rooms/drawers 结构化索引，检索可按范围执行
- 检索后端可插拔：ChromaDB 默认，Milvus/Qdrant/pgvector 等可选
- 以 MCP stdio 服务器接入 Claude Code 等客户端，支持 Docker 多架构镜像

## 适用场景

- 让 Claude Code 会话历史可被语义检索与回顾
- 团队通过 hub 服务器共享记忆库
- 本地离线管理项目与对话知识，数据不出本机

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L22: MemPalace stores your conversation history as verbatim text and retrieves
> L127: Wire it into an MCP client (e.g. Claude Code) as a stdio server. Mount

## 星数曲线

```mermaid
xychart-beta
    title "MemPalace/mempalace 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 60760 --> 61269
    line [60802, 60813, 60831, 60849, 60870, 60892, 60904, 60915, 60927, 60931, 60945, 60953, 60982, 61013, 61036, 61049, 61065, 61085, 61119, 61132, 61145, 61151, 61162, 61189, 61204, 61227, 61227]
```

2026-12-04 60,802 → 2027-01-02 61,227（+425）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `dd0589310a8b` · [字段定义](../../DATASET.md)*
