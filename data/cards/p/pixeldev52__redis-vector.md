# pixeldev52/redis-vector

⭐ 674 · Rust · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/pixeldev52/redis-vector) · [官网](https://pixeldev52.github.io/redis-vector/) · 个人维护

**面向后端工程师的 Redis 向量搜索参考页：索引与查询一站式说明**

一个关于 Redis 内置向量索引与搜索能力的独立参考页面（MIT 许可，非 Redis Ltd. 官方）。以一名在推荐系统创业公司工作的后端工程师视角，覆盖日常工作流程：用 FT.CREATE 建立 HNSW 向量索引、脚本写入 hash/JSON 数据、用 FT.SEARCH KNN 加过滤器做相似度查询、FT.INFO 监控索引进度，以及索引定义导出为版本化脚本供团队复现。附带主题标签与参考页入口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 FT.CREATE/FT.SEARCH KNN/FT.INFO 的完整工作流示例
- hash 与 JSON 字段混合 schema 设计与维度/距离度量选型建议
- 索引定义与 fixture 导出为版本化脚本的团队协作流程
- 面向 Windows 10/11 环境的参考页入口

## 适用场景

- 在已有 Redis 目录数据上搭建产品相似度/语义搜索
- 设计向量字段维度与距离度量前查阅 schema 规划建议
- 团队内复现向量索引 schema 与召回基线

## 场景标签

`语义搜索` `教程课程` · 领域:知识与检索

## 证据(README 行号)

> L3:  Status Active&nbsp;&nbsp;Windows 10 | 11&nbsp;&nbsp;Type Reference&nbsp;&nbsp;License MIT&nbsp;&nbsp;Version 2026
> L59: Redis is a trademark of Redis Ltd. Redis Vector here refers to the vector indexing and search capability built into

## 星数曲线

```mermaid
xychart-beta
    title "pixeldev52/redis-vector 星数(近 9 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 636
    line [50, 184, 254, 375, 436, 505, 569, 583, 583]
```

2026-12-24 50 → 2027-01-02 583（+533）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `eb1b7429636f` · [字段定义](../../DATASET.md)*
