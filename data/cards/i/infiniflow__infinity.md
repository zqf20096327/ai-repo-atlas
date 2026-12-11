# infiniflow/infinity

⭐ 4,793 · C++ · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/infiniflow/infinity) · [官网](https://infiniflow.org) · 组织维护

**面向 LLM 应用的数据库：向量/全文混合检索**

Infinity 是一个自称 AI-native 的数据库，支持稠密向量、稀疏向量、张量、全文及结构化数据的混合检索，附带 RRF、加权和、ColBERT 等 reranker。采用单二进制无依赖架构，服务端以 Docker 或二进制部署，客户端通过 Python SDK 或 HTTP API 访问，也可作为模块嵌入 Python。README 给出的性能数据为 0.1 毫秒级向量查询延迟与 15K+ QPS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 稠密/稀疏向量、张量与全文混合检索，支持过滤
- 支持 RRF、weighted sum、ColBERT 等多种 reranker
- 单二进制无依赖架构，可嵌入 Python 作为模块
- 提供 Python API 与 HTTP API

## 适用场景

- 为 RAG 问答系统搭建检索后端
- 构建搜索与推荐应用的向量检索层
- 对话与内容生成应用中的知识检索

## 场景标签

`语义搜索` `向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L3:  The AI-native database built for LLM applications, providing incredibly fast hybrid search of dense embedding, spar
> L10: Infinity is a cutting-edge AI-native database that provides a wide range of search capabilities for rich data types
> L41: - A single-binary architecture with no dependencies, making deployment a breeze.

## 星数曲线

```mermaid
xychart-beta
    title "infiniflow/infinity 星数(近 18 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 4762 --> 4795
    line [4764, 4765, 4766, 4769, 4770, 4771, 4772, 4773, 4775, 4778, 4779, 4780, 4784, 4786, 4787, 4788, 4793, 4793]
```

2026-11-12 4,764 → 2026-12-11 4,793（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `74ff80d640c8` · [字段定义](../../DATASET.md)*
