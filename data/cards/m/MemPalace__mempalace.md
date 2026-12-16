# MemPalace/mempalace

⭐ 60,945 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/MemPalace/mempalace) · [官网](http://mempalaceofficial.com/) · 组织维护

**本地优先的 AI 对话记忆系统：原样存储并语义检索历史**

MemPalace 将用户的 AI 对话历史以原文形式存储并用语义检索，不摘要不改写；索引按人/项目（wings）、主题（rooms）分层（drawers），检索可按范围限定。检索后端可插拔，默认 ChromaDB，另支持 sqlite_exact、rust_exact、milvus、qdrant、pgvector。以 Python CLI、MCP stdio 服务器与 Docker 镜像分发，可接入 Claude Code 等 MCP 客户端。默认路径无需 API 调用，数据默认留在本地；Android 原生安装暂不支持，GPU 镜像仅 x86_64。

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

## 动量与使用信号

- 维护:`active` — 距上次 push 0.6 天,年发版 19,146 位贡献者
- 涨星:近 1 天 **+19**(自 20261016 起算)
- 安装:npm 包 `skills` 月下载 23,786,800
- 平台:LINUX / ANDROID · 协议:OPENAI-API / MCP / OLLAMA

## 能力要点

- 原文逐字存储加语义检索，默认路径无 API key、无 LLM 调用
- 可插拔检索后端：ChromaDB 默认，另含 Milvus/Qdrant/pgvector 等
- 通过 MCP stdio/HTTP 接入 Claude Code 等 MCP 客户端
- 提供 GPU Docker 镜像（CUDA，x86_64-only）与 Rust 原生向量引擎

## 适用场景

- 让编码 Agent 在回答前先检索过往会话记录
- 团队共享一个记忆枢纽（shared-brain hub）
- 把 Claude Code 会话历史按项目归档并可搜索

## 场景标签

`语义搜索` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L22: MemPalace stores your conversation history as verbatim text and retrieves
> L125: Wire it into an MCP client (e.g. Claude Code) as a stdio server. Mount
> L196: ChromaDB is the default and needs no configuration. MemPalace also ships a

## 星数曲线

```mermaid
xychart-beta
    title "MemPalace/mempalace 星数(近 25 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 60542 --> 60981
    line [60578, 60597, 60607, 60628, 60642, 60648, 60661, 60674, 60698, 60730, 60743, 60756, 60766, 60793, 60802, 60813, 60831, 60849, 60870, 60892, 60904, 60915, 60927, 60931, 60945]
```

2026-11-17 60,578 → 2026-12-16 60,945（+367）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `441ac3486179` · [字段定义](../../DATASET.md)*
