# ostrium-labs/loams

⭐ 39 · Rust · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/ostrium-labs/loams) · [官网](https://loams.dev) · 组织维护

**面向 agent 开发团队的自托管 Rust 数据平台与开发环境**

由 Ostrium Labs 开发的开源工具集：底层是基于 Rust、以对象存储桶（S3/GCS/Azure/RustFS/本地目录）为唯一数据源的数据平台，提供混合检索（向量+BM25+过滤，RRF 融合）、响应式文档、图、SQL/Postgres 兼容层与持久化 agent 任务执行；上层包含 Loams Studio（并排运行 coding agent 的开发环境，每个 agent 在独立 git worktree）与 Software Factory（Forgejo/Zulip/Plane 等工具链集成）。通过 Docker Compose 自托管运行，或 cargo 构建单机引擎。0.x 阶段 API 与磁盘格式可能在次版本间变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 混合检索（向量、BM25、过滤器经 RRF 融合）在单个 DataFusion 查询中完成
- 兼容 Qdrant/Elasticsearch 客户端及 LangChain/LlamaIndex，无需修改即接入
- Loams Studio 以 git worktree 隔离运行 Claude Code、Codex 等多个 coding agent
- 数据存于自有对象存储桶的开放格式，计算跑在自有账户

## 适用场景

- 以 AI agent 交付服务、需控制每次运行成本的公司自托管基础设施
- 团队在同一界面并排运行多个 coding agent 并对比合并结果
- 用对象存储替代多套有状态集群承载检索与数据库负载

## 场景标签

`编码 Agent` `语义搜索` `RAG` · 领域:编码与开发

## 证据(README 行号)

> L13: Loams is open-source tooling for building software with AI agents: **Loams Studio (The Field)** runs your coding ag
> L33: Underneath the products is the data platform. A typical AI application runs Elasticsearch, Qdrant, a graph database
> L38: - **Drop-in APIs.** Existing Qdrant and Elasticsearch clients (and LangChain and LlamaIndex on top of them) work un

## 星数曲线

```mermaid
xychart-beta
    title "ostrium-labs/loams 星数(近 5 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-21", "2026-12-06"]
    y-axis "stars" 32 --> 40
    line [33, 37, 38, 39, 39]
```

2026-11-06 33 → 2026-12-06 39（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `83580f132464` · [字段定义](../../DATASET.md)*
