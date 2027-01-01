# mlimarenko/IronRAG

⭐ 53 · Rust · MIT · 推送 2026-12-28 · [GitHub](https://github.com/mlimarenko/IronRAG) · 个人维护 · 中文 README

**自托管团队文档搜索问答系统，答案带来源引用**

自托管的知识库检索与问答服务：通过 Web 应用、REST API 或 MCP 客户端检索文档并提问，grounded_answer 生成带引用的答案，也可返回原文片段。后端为 Rust，存储层使用 PostgreSQL 与 pgvector 保存文档、向量与图，Redis 缓存，前端 React；提供 Docker Compose 单机安装脚本与 Kubernetes/Helm 部署文档，内置 BookStack、Confluence、YouTrack、Git 仓库连接器同步内容。安装器支持 memory profile（micro/small）选择。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- grounded_answer 生成带引用的答案，可检索片段并阅读原文
- Web 应用、REST API 与 MCP 客户端三种接入方式
- PostgreSQL+pgvector 存储文档、向量与图，S3 兼容对象存储存原文件
- 提供 Docker Compose 安装脚本与 Kubernetes/Helm 部署路径

## 适用场景

- 团队自托管知识库，文档问答并保留来源引用
- 通过 MCP 让 AI agent 接入企业文档检索
- 同步 Confluence/BookStack/YouTrack/Git 内容到统一搜索

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L17: Search your documents and ask questions in the web app, over REST or from an
> L18: MCP client. Use `grounded_answer` for an answer with citations, or search for
> L56: PostgreSQL with pgvector stores documents, vectors and the graph. Original

## 星数曲线

```mermaid
xychart-beta
    title "mlimarenko/IronRAG 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-13", "2027-01-01"]
    y-axis "stars" 51 --> 54
    line [52, 53, 53]
```

2026-12-03 52 → 2027-01-01 53（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `6d0ae5f6d526` · [字段定义](../../DATASET.md)*
