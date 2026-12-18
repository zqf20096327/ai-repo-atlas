# mlimarenko/IronRAG

⭐ 53 · Rust · MIT · 推送 2026-12-13 · [GitHub](https://github.com/mlimarenko/IronRAG) · 个人维护 · 中文 README

**自托管文档搜索问答服务，为团队与 AI agent 提供带出处的回答**

IronRAG 是一个自托管的文档检索与问答系统：搜索用户文档并以引用来源的形式返回答案，`grounded_answer` 工具返回带来源的答案，也可检索片段并阅读原文；访问方式包括 Web 应用、REST API 与 MCP 客户端。后端以 Rust 实现，使用 PostgreSQL+pgvector 存储文档、向量与图，Redis 缓存结果，原始文件可存于卷或 S3 兼容存储；通过 Docker Compose 或 Kubernetes 部署，单机安装建议 4 vCPU/6 GiB 内存，提供 micro/small 等安装档位与容量规划文档。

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

- grounded_answer 工具返回带来源引用的答案
- Rust 后端 + PostgreSQL/pgvector 存储，支持图（graph）结构探索
- MCP API 接入 AI 客户端，Web/REST API 多种访问方式
- 连接器同步 BookStack、Confluence、YouTrack、Git 仓库

## 适用场景

- 团队内部知识库的文档搜索与带引用问答
- 给 AI agent 提供 MCP 接口做有出处的文档检索
- 把 Confluence/YouTrack/Git 等内容同步进统一知识库

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L15: IronRAG searches your documents and answers questions with citations. Use the
> L16: web app, REST API or an MCP client. The `grounded_answer` tool returns an answer
> L54: PostgreSQL with pgvector stores documents, vectors and the graph. Original

## 星数曲线

```mermaid
xychart-beta
    title "mlimarenko/IronRAG 星数(近 4 点)"
    x-axis ["2026-11-19", "2026-11-26", "2026-12-13", "2026-12-18"]
    y-axis "stars" 50 --> 54
    line [51, 52, 53, 53]
```

2026-11-19 51 → 2026-12-18 53（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `6a76f0c24d13` · [字段定义](../../DATASET.md)*
