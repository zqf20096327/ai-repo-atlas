# dathere/qsv

⭐ 3,959 · Rust · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/dathere/qsv) · [官网](https://qsv.dathere.com) · 组织维护

**面向数据工作者的命令行表格数据处理与增强工具包**

基于 Rust 的表格数据（CSV/TSV/JSONL/Parquet/电子表格等）命令行工具包，提供查询、切片、排序、统计、过滤、连接、去重、地理编码、格式转换、校验与文档化等数十个可组合命令。含 AI 相关能力：`describegpt` 可用任意 OpenAI API 兼容的云/本地 LLM 推断数据字典、描述与标签或基于 SQL RAG 回答问题，`apply summarize` 用 LLM 压缩列摘要；另提供 Luau/Python 表达式扩展与 MCP Server、Cowork Plugin 安装形态。部分命令依赖可选特性或外部服务。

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

- 数十个可组合的表格数据处理命令，支持 CSV/JSONL/Parquet/Excel 等格式
- describegpt 使用任意 OpenAI API 兼容 LLM 生成数据字典/描述/标签并支持 SQL RAG 问答
- Luau 脚本作为内置 DSL 构建数据管道，py 命令支持逐行执行 Python 表达式
- 支持 FAIR 化元数据推断（DCAT-US v3、DCAT-AP v3、Croissant 1.1）与离线地理编码

## 适用场景

- 对大型 CSV 数据做清洗、去重、连接与统计分析
- 用 LLM 为数据集生成元数据字典与标签实现 FAIR 化
- 从 Geonames/GeoLite2 离线批量地理编码地址
- 通过 Luau/Python 表达式构建可复用的数据处理管道

## 场景标签

 · 领域:数据工程/数据清洗

## 证据(README 行号)

> L16: qsv logo _Hi-ho "Quicksilver" away!_ original logo details * Base AI-reimagined logo * Event logo archive |qsv is a
> L34: |describegpt 📇🗃️🤖🌐🪄📚⛩️ CKAN|Infer a "neuro-symbolic" Data Dictionary, Description & Tags or ask questions about a C
> L70: |profile✨ 📇🧠🤖🌐📚🌎⛩️ CKAN|Extract, derive & infer metadata from a CSV (local path or URL) - using the statistical pro

## 星数曲线

```mermaid
xychart-beta
    title "dathere/qsv 星数(近 26 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 3807 --> 3972
    line [3820, 3821, 3830, 3842, 3823, 3824, 3825, 3826, 3828, 3831, 3834, 3838, 3843, 3848, 3857, 3866, 3876, 3885, 3890, 3900, 3915, 3929, 3935, 3945, 3959, 3959]
```

2026-11-08 3,820 → 2026-12-08 3,959（+139）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 low · 依据 README sha `c472aa8154f3` · [字段定义](../../DATASET.md)*
