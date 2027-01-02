# FullAgent/fulling

⭐ 2,451 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/FullAgent/fulling) · [官网](https://fulling.ai) · 组织维护 · 中文 README

**面向文档与关系型数据的 AI 数据服务：问数、溯源、生成看板**

Fulling 定位为 API 优先的 AI 数据服务，覆盖合同等文档与 PostgreSQL 关系表：自然语言提问后追溯每条答案到原始页面/单元格，支持在授权全集上计算总量、保存为看板与定时工作流。核心机制包括版本化原件与证据分离、语义目录统一指标定义、Rust 权限引擎按交集约束 agent 行为。注意：当前处于设计阶段，HTTP 服务器尚未实现，仅提供 Rust 合成示例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 答案可溯源到原始页面、单元格或行，证据与解释分离
- 检索采用关键词与语义并行搜索及倒数排名融合，可加 reranker
- 总量计算覆盖完整授权人群并报告未解决行
- 数据、流程、视图三部分独立版本化的可复用工作流

## 适用场景

- 从合同文档与客户表中问答并生成区域看板
- 定时刷新指标并保留每次运行的输入版本
- 在字段级权限约束下与 agent 共享数据分析

## 场景标签

`数据分析` `工作流自动化` `文档问答` · 领域:效率与自动化

## 证据(README 行号)

> L3: **An API-first, AI-native data service for documents and relational data.**
> L7: Bring your own agent client. Use the HTTP API to retrieve evidence for your
> L15: > **Design stage.** The API is a draft. The HTTP server is not implemented yet.

## 星数曲线

```mermaid
xychart-beta
    title "FullAgent/fulling 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-23", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2444 --> 2452
    line [2445, 2446, 2447, 2450, 2451, 2451]
```

2026-12-04 2,445 → 2027-01-02 2,451（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `339779f60a68` · [字段定义](../../DATASET.md)*
