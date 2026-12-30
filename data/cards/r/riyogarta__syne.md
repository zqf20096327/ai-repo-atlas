# riyogarta/syne

⭐ 16 · Python · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/riyogarta/syne) · 个人维护 · 中文 README

**自托管个人 AI 助手：长期记忆存储在自己的服务器上**

运行在自有服务器上的自托管 AI agent，通过 Telegram、WhatsApp、Discord 或 CLI 交互，各渠道共享同一份记忆，全部数据存于用户自己的 PostgreSQL。核心机制：不做对话摘要压缩，采用 pgvector 余弦相似度 + BM25 混合检索与知识图谱遍历召回历史内容；记忆仅在用户明确要求时写入并去重。限制：需 Linux/WSL2 服务器，最低 2 vCPU/2GB RAM，Docker 必需，聊天模型需用户自备 API key 或账号登录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无摘要压缩的长期记忆：混合检索（pgvector+BM25 倒数排名融合）+ 知识图谱 1-2 跳关系遍历
- 记忆仅在用户明确指令时写入，相似度去重、不覆盖
- 多级权限（owner/family/public）按工具的八进制控制，破坏性操作需 consent gate
- 运行时配置存于 PostgreSQL 表，通过对话修改，无配置文件

## 适用场景

- 在自有服务器上部署一个跨渠道共享记忆的个人 AI 助手
- 把经文、规章、产品文档等语料加载为记忆来源，要求回答带引用核查
- 通过 Telegram 命令管理数据库备份、模型配置等运维操作

## 场景标签

`AI 助手` `Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L5: Syne runs on your own server and talks to you on Telegram, WhatsApp, Discord, or the terminal (`syne cli`), all shar
> L11: - **Long memory without compaction.** Most agents summarize old conversation once the context window fills up, and 
> L20: - **Persistent long-term memory**: hybrid search (pgvector + BM25) plus a knowledge graph for entity-relation queri

## 星数曲线

```mermaid
xychart-beta
    title "riyogarta/syne 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-30"]
    y-axis "stars" 14 --> 18
    line [15, 16, 17, 16, 16]
```

2026-12-01 15 → 2026-12-30 16（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `f77d6b1a84fd` · [字段定义](../../DATASET.md)*
