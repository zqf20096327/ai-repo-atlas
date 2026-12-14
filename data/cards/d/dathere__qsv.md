# dathere/qsv

⭐ 3,997 · Rust · NOASSERTION · 推送 2026-12-13 · [GitHub](https://github.com/dathere/qsv) · [官网](https://qsv.dathere.com) · 组织维护

**面向数据处理者的神经符号表格数据清洗与增强工具包**

qsv 是一个用于查询、切片、排序、分析、过滤、富化、转换、校验、地理编码、格式转换、可视化、FAIR 化、对话、连接与编目表格数据（CSV/TSV/SSV、JSONL、parquet、电子表格等）的工具包，命令简单、可组合，以 CLI、MCP Server 与 Cowork 插件形式安装。部分命令集成 LLM 能力：`apply summarize` 使用任意 OpenAI API 兼容的本地/商业 LLM 压缩列内容，`describegpt` 基于可配置提示文件生成数据字典、描述与标签并支持 SQL RAG 问答；`geocode` 提供离线 Geonames/GeoLite2 与在线 OpenCage、NYC Geoclient、US Census 地理编码。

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

- 支持 CSV/TSV/SSV、JSONL、parquet、Excel/ODS 等多种格式输入与转换
- describegpt/apply 可接入任意 OpenAI API 兼容的云端或本地 LLM
- geocode 支持离线 Geonames/GeoLite2 数据库及在线 OpenCage、Geoclient、US Census 服务
- luau 脚本作为内置 DSL 构建生产级数据管道

## 适用场景

- 清洗、校验和转换大规模 CSV 数据文件
- 为数据集生成数据字典、标签与 DCAT 元数据实现 FAIR 化
- 对地址数据进行批量离线/在线地理编码
- 通过对话式 SQL RAG 询问 CSV 数据相关问题

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L16: qsv logo _Hi-ho "Quicksilver" away!_ original logo details * Base AI-reimagined logo * Event logo archive |qsv is a
> L22: |apply✨ 📇🧠🤖🚀🔣👆⛩️|Apply series of string, date, math & currency transformations to given CSV column/s. It also has s
> L34: |describegpt 📇🗃️🤖🌐🪄📚⛩️ CKAN|Infer a "neuro-symbolic" Data Dictionary, Description & Tags or ask questions about a C

## 星数曲线

```mermaid
xychart-beta
    title "dathere/qsv 星数(近 25 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 3807 --> 4016
    line [3824, 3825, 3826, 3828, 3831, 3834, 3838, 3843, 3848, 3857, 3866, 3876, 3885, 3890, 3900, 3915, 3929, 3935, 3945, 3959, 3983, 3994, 3999, 3988, 3997]
```

2026-11-15 3,824 → 2026-12-14 3,997（+173）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 low · 依据 README sha `1341dedf0d54` · [字段定义](../../DATASET.md)*
