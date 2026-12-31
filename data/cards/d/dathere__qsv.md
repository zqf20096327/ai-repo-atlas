# dathere/qsv

⭐ 3,943 · Rust · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/dathere/qsv) · [官网](https://qsv.dathere.com) · 组织维护

**面向数据工作者的表格数据清洗、转换与分析 CLI 工具集**

以 Rust 编写的表格数据（CSV/TSV/SSV、JSONL、parquet、电子表格）处理工具包，命令涵盖查询、切片、排序、统计、过滤、清洗、地理编码、格式转换、校验、连接与文档化等，命令可组合使用。AI 相关机制包括：`describegpt`/`apply` 等命令可调用任意 OpenAI API 兼容的本地或云端 LLM 生成数据字典、描述、标签与 SQL RAG 问答；支持 CKAN/DCAT 元数据规范与 FAIR 化流程，提供 CLI、MCP Server 与 Cowork 插件三种安装形态。部分命令依赖可选特性（如 polars）或外部服务。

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

- describegpt 用 OpenAI API 兼容 LLM（本地或商业）推断数据字典、描述与标签，支持 SQL RAG 问答
- geocode 支持离线 Geonames/GeoLite2 数据库与 OpenCage、NYC Geoclient、US Census 在线地理编码
- luau 脚本作为 DSL 支持逐行计算、聚合与带查找表的生产级数据管道
- profile 支持按 DCAT-US v3、DCAT-AP v3、Croissant 1.1 规范推断元数据

## 适用场景

- 对大规模 CSV 做清洗、去重、排序与统计分析
- 为开放数据门户生成 CKAN/DCAT 元数据实现 FAIR 化
- 用本地或云端 LLM 对表格数据提问并生成描述
- 批量地理编码与地址数据增强

## 场景标签

`RAG` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L16: qsv logo _Hi-ho "Quicksilver" away!_ original logo details * Base AI-reimagined logo * Event logo archive |qsv is a
> L34: |describegpt 📇🗃️🤖🌐🪄📚⛩️ CKAN|Infer a "neuro-symbolic" Data Dictionary, Description & Tags or ask questions about a C
> L70: |profile✨ 📇🧠🤖🌐📚🌎⛩️ CKAN|Extract, derive & infer metadata from a CSV (local path or URL) - using the statistical pro

## 星数曲线

```mermaid
xychart-beta
    title "dathere/qsv 星数(近 21 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 3890 --> 4015
    line [3900, 3915, 3929, 3935, 3945, 3959, 3983, 3994, 3999, 3988, 3997, 4005, 3928, 3929, 3930, 3931, 3932, 3936, 3937, 3941, 3943]
```

2026-12-02 3,900 → 2026-12-31 3,943（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 low · 依据 README sha `e852012ce08b` · [字段定义](../../DATASET.md)*
