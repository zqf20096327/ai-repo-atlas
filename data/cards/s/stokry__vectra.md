# stokry/vectra

⭐ 13 · Ruby · MIT · 推送 2026-11-03 · [GitHub](https://github.com/stokry/vectra) · [官网](https://vectra-docs.netlify.app/) · 个人维护

**向量数据库的统一 Ruby 客户端：一次编写切换后端**

面向 Ruby/Rails 开发者的向量数据库客户端，提供统一 API 覆盖 Pinecone、Qdrant、Weaviate、pgvector 与内存后端，一行配置即可切换。内置断路器、限流、指数退避重试、连接池、LRU 缓存与四套可观测性后端；提供 ActiveRecord `has_vector` DSL、`vectra:index` 生成器、跨提供商标迁移工具与 Rack 风格中间件系统（含日志、PII 脱敏、成本追踪）。要求 Ruby 3.2+，通过 Gem 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 API 覆盖 5 个向量库后端，一行切换
- Rails ActiveRecord 集成与 `vectra:index` 生成器
- 内置断路器、限流、重试、缓存等可靠性模式
- Rack 风格中间件系统（日志/重试/PII 脱敏/成本追踪）

## 适用场景

- Rails 应用中为模型添加向量检索能力
- 跨向量数据库复制与迁移数据
- 电商语义搜索与 RAG 上下文检索场景接入向量库

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L18:  A unified Ruby client for vector databases.
> L23: ## Supported Providers
> L76: - **🏗️ Rails Ready** - ActiveRecord integration with `has_vector` DSL

## 星数曲线

```mermaid
xychart-beta
    title "stokry/vectra 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-11-30 13 → 2026-12-29 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `5c61baf45a4a` · [字段定义](../../DATASET.md)*
