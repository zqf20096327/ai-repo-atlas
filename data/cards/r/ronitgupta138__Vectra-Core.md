# ronitgupta138/Vectra-Core

⭐ 65 · Java · MIT · 推送 2026-12-27 · [GitHub](https://github.com/ronitgupta138/Vectra-Core) · 个人维护

**Java 21 内存向量搜索引擎：为嵌入提供毫秒级 KNN 检索**

用 Java 21 Project Loom 虚拟线程实现的零本地依赖内存向量数据库与 ANN 检索引擎，核心为 HNSW 图索引、SQ8 标量量化（Float32 压缩至 1 字节）与元数据谓词过滤，支持 128 至 1536 维嵌入的余弦、欧氏、点积相似度计算，并通过 REST API 提供集合创建、向量插入与 KNN 搜索接口。README 附基准数据：2,000 条 128 维嵌入、1,000 并发下 16,949 QPS、p50 延迟 0.283 ms、Recall@5 >92.5%。运行依赖 Java 21，源码 clone 后启动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- HNSW 图索引 + SQ8 标量量化，内存 4 倍压缩
- Project Loom 虚拟线程支撑高并发检索（README 标注 16,000+ QPS）
- 元数据过滤在 Layer 0 图遍历中前置剔除候选
- REST API 支持集合创建、插入与 KNN 搜索

## 适用场景

- 为嵌入检索搭建内存向量索引服务
- 对 128-1536 维嵌入做亚毫秒级近邻搜索
- 在内存受限场景用 SQ8 量化降低向量存储开销

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L25: **Vectra Core** is an ultra-fast, zero-native-dependency in-memory vector database and Approximate Nearest Neighbor
> L107: ## 🚀 Quickstart

## 星数曲线

```mermaid
xychart-beta
    title "ronitgupta138/Vectra-Core 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 64 --> 66
    line [65, 65]
```

2026-12-03 65 → 2027-01-02 65（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `7290b72d673e` · [字段定义](../../DATASET.md)*
