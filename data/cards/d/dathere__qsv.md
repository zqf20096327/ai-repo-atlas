# dathere/qsv

⭐ 3,929 · Rust · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/dathere/qsv) · [官网](https://qsv.dathere.com) · 组织维护

**面向数据工程者的神经符号 CSV 数据处理工具箱**

用 Rust 编写的表格数据处理命令行工具箱，覆盖查询、切片、排序、统计分析、过滤、富化、转换、校验、地理编码、格式转换、可视化与 FAIR 化等操作，支持 CSV/TSV/JSONL/Parquet/Excel 等格式。AI 相关机制：apply 的 summarize 子命令与 describegpt 命令可调用任意 OpenAI API 兼容的本地或云端 LLM 生成数据字典、描述与标签，或通过 SQL RAG 回答数据问题；profile 命令按 DCAT/Croissant 等元数据规范推断元数据。另提供 CLI、MCP Server 与 Cowork Plugin 三种安装形态。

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

- describegpt 支持任意 OpenAI API 兼容的本地/云端 LLM，生成数据字典与 SQL RAG 问答
- profile 命令按 DCAT-US v3/DCAT-AP v3/Croissant 1.1 规范推断元数据，实现 FAIR 化
- 内置离线地理编码（Geonames/GeoLite2）及 OpenCage、NYC Geoclient 等在线服务
- luau 脚本作为 DSL 构建生产级数据管道，另有 Polars 引擎加速的大文件连接/透视

## 适用场景

- 对大规模 CSV 数据做清洗、校验、统计与去重
- 用 LLM 为数据集生成数据字典、描述和标签
- 批量地理编码地址并富化人口普查数据
- 为开放数据平台生成 DCAT/Croissant 元数据

## 场景标签

`RAG` `数据分析` `文档解析` · 领域:效率与自动化

## 证据(README 行号)

> L16: qsv logo _Hi-ho "Quicksilver" away!_ original logo details * Base AI-reimagined logo * Event logo archive |qsv is a
> L34: |describegpt 📇🗃️🤖🌐🪄📚⛩️ CKAN|Infer a "neuro-symbolic" Data Dictionary, Description & Tags or ask questions about a C

## 星数曲线

```mermaid
xychart-beta
    title "dathere/qsv 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 3809 --> 4022
    line [3826, 3828, 3831, 3834, 3838, 3843, 3848, 3857, 3866, 3876, 3885, 3890, 3900, 3915, 3929, 3935, 3945, 3959, 3983, 3994, 3999, 3988, 3997, 4005, 3928, 3929]
```

2026-11-18 3,826 → 2026-12-17 3,929（+103）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `18ed9e03233c` · [字段定义](../../DATASET.md)*
