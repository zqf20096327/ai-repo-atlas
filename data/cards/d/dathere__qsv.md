# dathere/qsv

⭐ 3,999 · Rust · NOASSERTION · 推送 2026-12-11 · [GitHub](https://github.com/dathere/qsv) · [官网](https://qsv.dathere.com) · 组织维护

**数据工程工具箱：查询/清洗/校验/富化表格数据并支持 LLM 推断**

用 Rust 编写的表格数据处理 CLI 工具集（qsv），覆盖 CSV/TSV/JSONL/Parquet/Excel 等格式的查询、切片、排序、统计、过滤、连接、地理编码、格式转换与文档化。含 100+ 可组合命令，部分命令支持索引加速与多线程。AI 相关机制：describegpt/profile 等命令可接入任意 OpenAI API 兼容的云端或本地 LLM，推断数据字典、描述与标签，或以确定性 SQL RAG 回答数据问题；另提供 MCP Server 与 Cowork Plugin 形态。安装途径含预编译二进制与源码构建。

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

- describegpt 支持任意 OpenAI API 兼容 LLM，推断数据字典/描述/标签并支持确定性 SQL RAG
- luau 脚本引擎作为内置 DSL 构建生产数据管道
- geocode 支持离线 Geonames/GeoLite2 数据库，离线路径 geocoding 吞吐量达 36 万条/秒
- 提供 CLI、MCP Server、Cowork Plugin 三种安装/使用形态

## 适用场景

- 批量清洗、校验与转换大型 CSV 数据集
- 为开放数据集自动生成数据字典与 DCAT 元数据（FAIRification）
- 用本地或云端 LLM 对表格数据提问与描述
- 对地址/位置数据做批量地理编码富化

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L16: qsv logo _Hi-ho "Quicksilver" away!_ original logo details * Base AI-reimagined logo * Event logo archive |qsv is a
> L34: |describegpt 📇🗃️🤖🌐🪄📚⛩️ CKAN|Infer a "neuro-symbolic" Data Dictionary, Description & Tags or ask questions about a C
> L22: |apply✨ 📇🧠🤖🚀🔣👆⛩️|Apply series of string, date, math & currency transformations to given CSV column/s. It also has s

## 星数曲线

```mermaid
xychart-beta
    title "dathere/qsv 星数(近 24 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 3806 --> 4016
    line [3823, 3824, 3825, 3826, 3828, 3831, 3834, 3838, 3843, 3848, 3857, 3866, 3876, 3885, 3890, 3900, 3915, 3929, 3935, 3945, 3959, 3983, 3994, 3999]
```

2026-11-13 3,823 → 2026-12-12 3,999（+176）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 low · 依据 README sha `26cef11f59ba` · [字段定义](../../DATASET.md)*
