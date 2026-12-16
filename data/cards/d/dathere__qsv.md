# dathere/qsv

⭐ 3,928 · Rust · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/dathere/qsv) · [官网](https://qsv.dathere.com) · 组织维护

**给数据工作者做 CSV 等表格数据的清洗转换命令行工具集**

以 Rust 编写的命令行数据整理工具集，支持对 CSV/TSV/JSONL/parquet/表格文件进行查询、切片、排序、统计、过滤、清洗、地理编码、格式转换、可视化、校验与文档化，命令可组合使用。部分命令（describegpt、apply 的 summarize 子命令）可调用任意 OpenAI API 兼容的云端或本地 LLM 生成数据字典、描述与标签或进行 SQL RAG 问答；另有 Luau/Python 表达式扩展、索引加速与磁盘缓存机制。提供 CLI、MCP Server 与 Cowalk Plugin 等安装形态。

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

- describegpt 可用 OpenAI API 兼容 LLM 推断数据字典/描述/标签并做 SQL RAG 问答
- luau/Python 表达式支持按行计算列、过滤与构建数据管道
- 索引机制使 count/sample/slice 等操作实现常数时间随机访问
- 支持 Geonames/GeoLite2 离线地理编码及 OpenCage/US Census 在线地理编码

## 适用场景

- 清洗和转换大批量 CSV 数据文件
- 为数据集生成元数据描述与标签以便 FAIR 化
- 对表格数据提问并得到带 SQL 依据的回答
- 对地址列进行批量地理编码

## 场景标签

 · 领域:数据工程/数据整理

## 证据(README 行号)

> L16: qsv logo _Hi-ho "Quicksilver" away!_ original logo details * Base AI-reimagined logo * Event logo archive |qsv is a
> L34: |describegpt 📇🗃️🤖🌐🪄📚⛩️ CKAN|Infer a "neuro-symbolic" Data Dictionary, Description & Tags or ask questions about a C
> L64: |luau✨ 📇🌐🔣📚 CKAN Luau|Create multiple new computed columns, filter rows, compute aggregations and build complex dat

## 星数曲线

```mermaid
xychart-beta
    title "dathere/qsv 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 3807 --> 4023
    line [3825, 3826, 3828, 3831, 3834, 3838, 3843, 3848, 3857, 3866, 3876, 3885, 3890, 3900, 3915, 3929, 3935, 3945, 3959, 3983, 3994, 3999, 3988, 3997, 4005, 3928]
```

2026-11-17 3,825 → 2026-12-16 3,928（+103）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 low · 依据 README sha `795261b4e40b` · [字段定义](../../DATASET.md)*
