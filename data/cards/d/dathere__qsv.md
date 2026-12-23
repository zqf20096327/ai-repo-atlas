# dathere/qsv

⭐ 3,932 · Rust · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/dathere/qsv) · [官网](https://qsv.dathere.com) · 组织维护

**面向数据工作者的快速表格数据清洗转换 CLI 工具箱**

qsv 是一个数据整理（data-wrangling）工具包，支持对 CSV/TSV/SSV、JSONL、parquet、电子表格等表格数据进行查询、切片、排序、统计、过滤、富化、转换、校验、地理编码、格式转换、可视化、FAIR 化、联接与文档化，命令可组合。部分命令接入 LLM：`apply summarize` 用 OpenAI API 兼容的本地或商业 LLM 汇总列，`describegpt` 用其推断数据字典/描述/标签并支持基于 SQL RAG 的问答，`profile` 按 DCAT/Croissant 等 schema 推断元数据。提供 CLI、MCP Server 与 Cowork Plugin 安装方式，另含 Luau/Python 表达式扩展与大量非 AI 命令。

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

- 100+ 个可组合的表格数据处理命令，含索引、外部排序、大文件去重等
- describegpt/apply 接入任意 OpenAI API 兼容的本地或云端 LLM
- geocode 支持离线 Geonames/GeoLite2 与在线 OpenCage、US Census 等多种地理编码
- 以 CLI、MCP Server 与 Cowork Plugin 形式提供

## 适用场景

- 批量清洗、校验、转换大规模 CSV 数据文件
- 用 LLM 为数据集生成数据字典、描述与标签
- 对地址/位置数据进行批量地理编码富化
- 为开放数据平台生成 DCAT 等 FAIR 元数据

## 场景标签

`RAG` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L16: qsv logo _Hi-ho "Quicksilver" away!_ original logo details * Base AI-reimagined logo * Event logo archive |qsv is a
> L22: |apply✨ 📇🧠🤖🚀🔣👆⛩️|Apply series of string, date, math & currency transformations to given CSV column/s. It also has s
> L34: |describegpt 📇🗃️🤖🌐🪄📚⛩️ CKAN|Infer a "neuro-symbolic" Data Dictionary, Description & Tags or ask questions about a C

## 星数曲线

```mermaid
xychart-beta
    title "dathere/qsv 星数(近 25 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 3827 --> 4021
    line [3843, 3848, 3857, 3866, 3876, 3885, 3890, 3900, 3915, 3929, 3935, 3945, 3959, 3983, 3994, 3999, 3988, 3997, 4005, 3928, 3929, 3930, 3931, 3932, 3932]
```

2026-11-24 3,843 → 2026-12-23 3,932（+89）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 low · 依据 README sha `f831269c0569` · [字段定义](../../DATASET.md)*
