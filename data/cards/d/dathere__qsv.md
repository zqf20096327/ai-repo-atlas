# dathere/qsv

⭐ 3,935 · Rust · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/dathere/qsv) · [官网](https://qsv.dathere.com) · 组织维护

**面向数据处理者的表格数据清洗转换 CLI 工具箱**

基于 Rust 的命令行数据整理工具包，覆盖 CSV/TSV/JSONL/parquet/电子表格的查询、排序、统计、过滤、地理编码、格式转换、校验、连接与文档化等操作，命令可组合使用。内置多线程与索引机制，支持处理超内存文件（Polars 引擎的 joinp/pivotp）。AI 相关能力包括：apply 的 summarize 子命令、describegpt 等命令可接入任意 OpenAI API 兼容的本地或云端 LLM 生成数据字典、描述与标签，并通过 SQL RAG 回答数据问题；另有 MCP Server 与 Cowork Plugin 形态。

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

- 命令行数据整理工具，支持 CSV/JSONL/parquet/Excel 等格式转换与校验
- describegpt 等命令接入任意 OpenAI API 兼容 LLM（本地或商业）生成数据字典与回答
- 内置地理编码（Geonames/GeoLite2 离线，OpenCage/US Census 在线）
- 支持 DCAT-US/DCAT-AP/Croissant 元数据规范映射与 FAIRification

## 适用场景

- 批量清洗、校验、转换大型 CSV 数据文件
- 为数据集自动生成数据字典与元数据标签
- 对表格数据做地理编码与统计富化

## 场景标签

`RAG` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L16: qsv logo _Hi-ho "Quicksilver" away!_ original logo details * Base AI-reimagined logo * Event logo archive |qsv is a
> L34: |describegpt 📇🗃️🤖🌐🪄📚⛩️ CKAN|Infer a "neuro-symbolic" Data Dictionary, Description & Tags or ask questions about a C
> L70: |profile✨ 📇🧠🤖🌐📚🌎⛩️ CKAN|Extract, derive & infer metadata from a CSV (local path or URL) - using the statistical pro

## 星数曲线

```mermaid
xychart-beta
    title "dathere/qsv 星数(近 25 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 3801 --> 3947
    line [3818, 3813, 3820, 3821, 3830, 3842, 3823, 3824, 3825, 3826, 3828, 3831, 3834, 3838, 3843, 3848, 3857, 3866, 3876, 3885, 3890, 3900, 3915, 3929, 3935]
```

2026-11-02 3,818 → 2026-12-05 3,935（+117）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `edd987a04dbc` · [字段定义](../../DATASET.md)*
