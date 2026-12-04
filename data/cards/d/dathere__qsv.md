# dathere/qsv

⭐ 3,929 · Rust · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/dathere/qsv) · [官网](https://qsv.dathere.com) · 组织维护

**面向数据处理者的命令行表格数据清洗与增强工具包**

基于 Rust 的命令行数据工具包，覆盖查询、切片、排序、统计、过滤、地理编码、格式转换、校验、连接与文档化等操作，支持 CSV/TSV/SSV、JSONL、parquet 及电子表格等格式。命令可组合使用，提供索引实现常量时间随机访问，Polars 特性下支持超内存多线程处理。AI 相关能力通过任意 OpenAI API 兼容的本地或云端 LLM 实现，如 `describegpt` 推断数据字典与标签、`apply summarize` 做列摘要，并提供 SQL RAG 问答；支持 DCAT/Croissant 元数据 schema 以实现 FAIR 化。提供 CLI、MCP Server 与 Cowork Plugin 三种安装形态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 命令组合式表格数据处理，索引下常量时间随机访问
- describegpt/apply 接任意 OpenAI API 兼容 LLM 生成数据字典、标签与摘要
- 离线地理编码（Geonames/GeoLite2 本地库），可达 360,000 条/秒
- 基于 DCAT-US/DCAT-AP/Croissant schema 的元数据推断与 FAIR 化

## 适用场景

- 批量清洗、校验与转换大型 CSV 数据文件
- 用本地或云端 LLM 为数据集生成数据字典与元数据
- 对地址数据做离线地理编码与人口普查区 enrich
- 为 CKAN 等数据门户做 FAIR 化元数据生成

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L16: qsv logo _Hi-ho "Quicksilver" away!_ original logo details * Base AI-reimagined logo * Event logo archive |qsv is a
> L34: |describegpt 📇🗃️🤖🌐🪄📚⛩️ CKAN|Infer a "neuro-symbolic" Data Dictionary, Description & Tags or ask questions about a C
> L70: |profile✨ 📇🧠🤖🌐📚🌎⛩️ CKAN|Extract, derive & infer metadata from a CSV (local path or URL) - using the statistical pro

## 星数曲线

```mermaid
xychart-beta
    title "dathere/qsv 星数(近 25 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 3802 --> 3940
    line [3817, 3818, 3813, 3820, 3821, 3830, 3842, 3823, 3824, 3825, 3826, 3828, 3831, 3834, 3838, 3843, 3848, 3857, 3866, 3876, 3885, 3890, 3900, 3915, 3929]
```

2026-11-01 3,817 → 2026-12-04 3,929（+112）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 low · 依据 README sha `1f8e30915f3e` · [字段定义](../../DATASET.md)*
