# neondatabase/examples

⭐ 83 · TypeScript · Apache-2.0 · 推送 2026-11-27 · [GitHub](https://github.com/neondatabase/examples) · [官网](https://fuzzy-semantic-search-nextjs-theta.vercel.app) · 组织维护

**Neon 数据库的集成示例与 starter 项目合集**

Neon 官方示例仓库，每个子目录是自包含项目：克隆后配置 DATABASE_URL 即可运行。内容覆盖 Next.js+Drizzle 脚手架、基于 pgvector 的 RAG/语义检索/混合检索/聊天机器人 starter、托管于 Neon Functions 的 Discord/Telegram/WhatsApp 机器人、结合向量与 BM25 全文检索的文档 CRUD API，以及 `neon functions new` 的模板 registry。面向使用 Neon（Databricks 旗下 Lakebase Postgres 云服务）的开发者与 agent 平台。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 RAG、语义检索、混合检索与聊天机器人 starter（pgvector）
- 每个子目录为自包含示例，配置 DATABASE_URL 即可运行
- 含 Discord/Telegram/WhatsApp 机器人示例（Neon Functions 托管）
- registry 目录提供脚手架模板来源

## 适用场景

- 在 Neon 上快速搭建 RAG 或向量检索应用原型
- 用 starter 项目在 Neon Functions 上部署聊天机器人
- 为开发/预览环境搭建 Neon 数据库脚手架

## 场景标签

`代码生成` `聊天机器人` `RAG` `语义搜索` · 领域:编码与开发

## 证据(README 行号)

> L3: # Neon examples
> L5: Example applications and starter projects for Neon. Each subdirectory is a self-contained example you can clone, con
> L10: - `ai/` - RAG, semantic search, hybrid search, and chatbot starters using pgvector on Neon.

## 星数曲线

```mermaid
xychart-beta
    title "neondatabase/examples 星数(近 7 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-13", "2026-11-22", "2026-12-01"]
    y-axis "stars" 80 --> 84
    line [81, 82, 81, 83, 82, 83, 83]
```

2026-10-29 81 → 2026-12-01 83（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `daa546593165` · [字段定义](../../DATASET.md)*
