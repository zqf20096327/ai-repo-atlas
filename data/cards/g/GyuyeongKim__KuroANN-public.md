# GyuyeongKim/KuroANN-public

⭐ 4 · C++ · Apache-2.0 · 推送 2026-11-25 · [GitHub](https://github.com/GyuyeongKim/KuroANN-public) · [官网](https://gyuyeongkim.github.io/KuroANN-public/) · 个人维护

**研究者在SSD上做过滤向量检索的系统，减少不必要的SSD读取**

KuroANN 是面向嵌入向量的带过滤近似最近邻（ANN）检索系统，原始向量保留在 SSD，内存中仅存每条向量的 PQ 压缩码。其机制是在首次 SSD 读取前通过 postings 计算过滤器的精确匹配数，再由按样本查询校准的 plan 表决定每条查询的搜索范围与停止时机，以避免读取过滤结果之外的候选。提供索引构建、过滤表达式、计划校准、检索、增量更新命令及 C++ 与 Python 接口；附带论文、浏览器演示和复现脚本，依赖 Linux 与 liburing 环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按过滤器匹配数确定每条查询的读取预算与停止时机
- 内存存 PQ 码、SSD 存原始向量，单候选一次 4 KiB 读取
- 提供 C++ 库、CLI 与 Python 绑定，支持插入/删除/合并更新
- 附带 arXiv 论文、浏览器录制 Demo 与结果复现脚本

## 适用场景

- 给 RAG 检索做带元数据过滤的向量搜索
- 电商场景按价格/类别过滤的相似商品检索
- 在 NVMe SSD 上承载超内存规模的向量索引

## 场景标签

`向量数据库` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L5:  Filtered vector search on SSDs, built to avoid unnecessary SSD reads.
> L15: KuroANN is an approximate nearest neighbor (ANN) search system for embedding vectors with filters, such as "reviews
> L79: You need Linux with `liburing`, a C++17 compiler, CMake, OpenMP, and Python 3 with NumPy. The scan uses AVX-512 whe

## 星数曲线

```mermaid
xychart-beta
    title "GyuyeongKim/KuroANN-public 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-25"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-21 4 → 2026-12-25 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `dc94e5218832` · [字段定义](../../DATASET.md)*
