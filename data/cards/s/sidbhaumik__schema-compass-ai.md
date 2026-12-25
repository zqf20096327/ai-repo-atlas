# sidbhaumik/schema-compass-ai

⭐ 3 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/sidbhaumik/schema-compass-ai) · 个人维护

**为数据迁移分析师做的语义级表/列映射匹配工具**

面向 Snowflake 与 Databricks 数据迁移场景的映射匹配工具：给定目标表和列，按语义与关键词检索源系统元数据，结合团队文档（历史 S2T 表格、Slack 导出、术语表）进行 RAG 证据核对，输出带置信度的候选排名、推荐理由与使用前检查项。评审通过的映射会被优先排序，被否决的会被抑制。以本地 Web 应用形式提供（Python 或 Docker），仅读取元数据不读取数据行；可选配置 Anthropic API key 启用 AI 复核。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语义+关键词的源到目标表/列匹配，输出置信度与理由
- RAG 证据核对：历史映射表、Slack 导出、项目术语表
- 支持导出 S2T 工作簿、草稿加载 SQL 与带测试的 dbt 项目
- 基准测试数据公开：加术语表和嵌入后首列命中 73%

## 适用场景

- 仓库迁移或并购整合时把旧字段映射到新模型
- 在 Snowflake/Databricks 上从遗留系统构建目标数据产品
- 映射到 OMOP 等标准模型前起草整表 S2T 清单

## 场景标签

`RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L3: **Find the right source table and column for every field of a target data product, with a confidence score, a plain-
> L5: When teams migrate or consolidate data in Snowflake or Databricks, analysts spend days searching the source system f

## 星数曲线

```mermaid
xychart-beta
    title "sidbhaumik/schema-compass-ai 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-23 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `a69d7517010c` · [字段定义](../../DATASET.md)*
