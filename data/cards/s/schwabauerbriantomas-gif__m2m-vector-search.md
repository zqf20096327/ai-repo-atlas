# schwabauerbriantomas-gif/m2m-vector-search

⭐ 24 · Python · AGPL-3.0 · 推送 2026-11-27 · [GitHub](https://github.com/schwabauerbriantomas-gif/m2m-vector-search) · 个人维护

**边缘设备上的向量搜索引擎：Gaussian splat 索引与 Vulkan/CUDA 加速**

Machine-to-Memory：一个纯 Python/NumPy 实现的向量搜索引擎，每个向量存储为 Gaussian splat（中心 μ、浓度 κ、幅度 α），查询经 HRM2 层次路由到粗簇而非全量扫描；结果附带基于能量的置信度，分布外查询可见饱和上限；元数据过滤器 fail-closed（未知算子抛错）。支持持久化与 HMAC 签名、FastAPI HTTP 服务、LangChain VectorStore 集成、Hebbian 反馈学习与显式调用的 SOC 整合。CPU 默认后端，CUDA/Vulkan 为可选 extra；无多 GPU 支持，LlamaIndex 仅为示例未真正集成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个向量以 Gaussian splat 表示，HRM2 层次路由代替全量扫描
- 每个结果输出 energy 与 confidence，分布外查询有可见上限
- fail-closed 元数据过滤器，在 top-k 之前执行
- LangChain VectorStore 集成与 BM25+向量 RRF 混合检索

## 适用场景

- 在资源受限的边缘设备上运行本地语义检索
- 为 RAG 应用提供带置信度标注的向量检索层
- 对检索结果做基于元数据过滤的精确召回
- 通过 REST API 在本地提供向量搜索服务

## 场景标签

`向量数据库` `语义搜索` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L9:  Machine-to-Memory &mdash; a vector search engine where every vector is a
> L39: - **LangChain integration** — a `VectorStore` (`M2MVectorStore`); the retriever is `as_retriever()`.
> L53: Extras: `[api]` for the HTTP service, `[langchain]`, `[embeddings]` (torch + sentence-transformers, also needed for

## 星数曲线

```mermaid
xychart-beta
    title "schwabauerbriantomas-gif/m2m-vector-search 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-11-26 24 → 2026-12-25 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `6e825873ca23` · [字段定义](../../DATASET.md)*
