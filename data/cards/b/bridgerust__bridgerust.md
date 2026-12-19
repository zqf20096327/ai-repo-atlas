# bridgerust/bridgerust

⭐ 27 · Rust · 推送 2026-11-13 · [GitHub](https://github.com/bridgerust/bridgerust) · [官网](https://bridgerust.dev) · 组织维护

**跨语言 Rust 基础库框架：向量库客户端与 datetime/队列工具**

Monorepo 交付三个部分：Embex（Python/Node.js 通用向量数据库客户端，统一 API 接入 7 个向量库，Rust 核心 + SIMD）；BridgeTime（Rust 驱动的 datetime 工具包）；BridgeRust 框架本身（用单个 #[export] 宏统一生成 PyO3 与 napi-rs 绑定）。附带 scaffold CLI（bridge）与 embex-cli。面向需要在 Python 与 Node.js 间复用 Rust 实现的开发者。BridgeTime/queue 部分与 AI 无直接关系；bridgeq 队列尚处 preview/alpha。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Embex：单一 API 支持 LanceDB/Qdrant/Pinecone/Chroma/PgVector/Milvus/Weaviate
- 切换后端仅需改一行配置
- #[export] 宏统一生成 PyO3 与 napi-rs 绑定
- bridge parity 命令校验 Rust 核心与原实现行为一致

## 适用场景

- RAG 系统中用统一客户端在不同向量库间切换
- 为 Python 和 Node.js 同时发布 Rust 库绑定
- 在 Rust 中实现核心并用宏导出到两个生态

## 场景标签

`RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L14: BridgeRust is a monorepo shipping two AI-infrastructure products — **Embex** and **BridgeTime** — and the **BridgeR
> L45: ### Embex — Universal Vector Database Client
> L83: The **BridgeRust** framework is the foundation both products are built on. It eliminates the complexity of managing

## 星数曲线

```mermaid
xychart-beta
    title "bridgerust/bridgerust 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 26 --> 28
    line [27, 27]
```

2026-11-20 27 → 2026-12-19 27（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e30bcf656ec3` · [字段定义](../../DATASET.md)*
