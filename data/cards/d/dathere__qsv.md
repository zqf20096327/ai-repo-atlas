# dathere/qsv

⭐ 3,931 · Rust · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/dathere/qsv) · [官网](https://qsv.dathere.com) · 组织维护

**面向数据工作者的神经符号化表格数据清洗命令行工具包**

用 Rust 编写的 CLI 工具集，覆盖表格数据（CSV/TSV/JSONL/Parquet/电子表格）的查询、切片、排序、统计、过滤、清洗、地理编码、格式转换、校验与文档化等环节，命令可组合使用。AI 相关机制：apply 的 summarize 子命令与 describegpt 可调用任意 OpenAI API 兼容的云端/本地 LLM 生成数据字典、描述与标签，支持基于 SQL RAG 的问答；profile 命令按 DCAT/Croissant 等元数据规范推断元数据以支持 FAIR 化。另提供 MCP Server 与 Cowork Plugin 安装途径，Luau 与 Python 表达式可作为内嵌 DSL 构建数据管道。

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

- describegpt/apply 支持任意 OpenAI API 兼容 LLM（本地或商业）生成数据字典、标签与问答
- profile 按 DCAT-US v3、DCAT-AP v3、Croissant 1.1 等规范推断元数据，支持 FAIR 化
- Luau 脚本作为内置 DSL 构建数据管道，py 命令支持按行执行 Python 表达式
- 内置 Geonames/GeoLite2 离线地理编码及 OpenCage、NYC Geoclient、US Census 在线路径

## 适用场景

- 对大批量 CSV 做清洗、去重、统计与格式转换
- 用本地或云端 LLM 为数据集自动生成数据字典和元数据
- 对地址数据做批量地理编码与人口普查区匹配
- 构建可复用的数据管道并输出 FAIR 元数据

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L16: qsv logo _Hi-ho "Quicksilver" away!_ original logo details * Base AI-reimagined logo * Event logo archive |qsv is a
> L34: |describegpt 📇🗃️🤖🌐🪄📚⛩️ CKAN|Infer a "neuro-symbolic" Data Dictionary, Description & Tags or ask questions about a C
> L70: |profile✨ 📇🧠🤖🌐📚🌎⛩️ CKAN|Extract, derive & infer metadata from a CSV (local path or URL) - using the statistical pro

## 星数曲线

```mermaid
xychart-beta
    title "dathere/qsv 星数(近 24 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-21"]
    y-axis "stars" 3822 --> 4021
    line [3838, 3843, 3848, 3857, 3866, 3876, 3885, 3890, 3900, 3915, 3929, 3935, 3945, 3959, 3983, 3994, 3999, 3988, 3997, 4005, 3928, 3929, 3930, 3931]
```

2026-11-22 3,838 → 2026-12-21 3,931（+93）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `585c1853add3` · [字段定义](../../DATASET.md)*
