# MinishLab/vicinity

⭐ 352 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/MinishLab/vicinity) · [官网](https://minish.ai/packages/vicinity/introduction) · 组织维护

**统一接口的轻量向量近邻检索库，可切换多种索引后端**

Vicinity 是一个低依赖的轻量向量存储库，为最近邻搜索提供统一接口，并支持在多个索引后端之间切换：BASIC 精确索引、HNSW、Usearch、Annoy、PyNNDescent、FAISS（flat/ivf/hnsw/lsh/量化等）、Voyager。提供保存/加载持久化、推送到 Hugging Face Hub 及从其加载、按 QPS 与召回率评测各后端的功能。各后端的距离度量与参数通过统一的配置结构指定。ANN 后端不支持动态删除；仅 FAISS、HNSW、Usearch 支持插入，BASIC 支持插入与删除。以 pip 包形式分发，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一接口封装多种向量索引后端，便于切换与实验
- 支持将向量库保存/加载并推送到 Hugging Face Hub
- 内置按 QPS 与 recall 评测不同后端的能力
- 声明最小依赖的轻量实现

## 适用场景

- 为嵌入向量做最近邻检索并在不同索引方法间比较
- 持久化向量库并与团队通过 Hugging Face Hub 共享
- 评测不同 ANN 后端在自己数据上的查询速度与召回率

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L25: Vicinity is a light-weight, low-dependency vector store. It provides a simple and intuitive interface for nearest n
> L29: This is where Vicinity comes in. Instead of learning a new interface for each new package or backend, Vicinity prov

## 星数曲线

```mermaid
xychart-beta
    title "MinishLab/vicinity 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-12-13", "2026-12-19"]
    y-axis "stars" 350 --> 354
    line [353, 352, 351, 352, 352]
```

2026-11-20 353 → 2026-12-19 352（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `c65ec9fa8b2c` · [字段定义](../../DATASET.md)*
