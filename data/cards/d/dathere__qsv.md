# dathere/qsv

⭐ 3,936 · Rust · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/dathere/qsv) · [官网](https://qsv.dathere.com) · 组织维护

**面向数据工作者的命令行表格数据处理与增强工具包**

qsv 是一个用 Rust 编写的神经符号（neuro-symbolic）数据整理工具包，提供 80+ 个可组合的命令，用于查询、切片、排序、分析、过滤、富化、转换、校验、地理编码、格式转换与文档化 CSV/TSV/JSONL/Parquet/表格文件。AI 相关机制包括：apply summarize 与 describegpt 使用任意 OpenAI API 兼容的本地或云端 LLM 生成列摘要、数据字典与标签，describegpt 支持基于 SQL RAG 的确定性问答；另有 luau 脚本 DSL、Polars 引擎加速 join/pivot、索引实现常量时间随机访问。安装途径覆盖 cargo、brew、二进制包与源码编译，并提供 MCP Server 与 Cowork Plugin 形态。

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

- describegpt/apply summarize 支持任意 OpenAI API 兼容 LLM（本地或商业）
- luau 脚本作为内置 DSL 构建生产级数据管道
- 索引实现常量时间随机访问，joinp 基于 Polars 可处理超内存文件
- 离线地理编码（Geonames/GeoLite2）与多源在线地理编码（OpenCage/Geoclient/US Census）

## 适用场景

- 对大规模 CSV 做统计、去重、连接、排序与校验
- 用 LLM 自动推断 CSV 的数据字典、描述与标签
- 从本地文件、URL 或 CKAN 缓存并复用表格数据
- 对地址数据做离线或在线地理编码与普查数据富化

## 场景标签

`RAG` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L16: qsv logo _Hi-ho "Quicksilver" away!_ original logo details * Base AI-reimagined logo * Event logo archive |qsv is a
> L22: |apply✨ 📇🧠🤖🚀🔣👆⛩️|Apply series of string, date, math & currency transformations to given CSV column/s. It also has s
> L34: |describegpt 📇🗃️🤖🌐🪄📚⛩️ CKAN|Infer a "neuro-symbolic" Data Dictionary, Description & Tags or ask questions about a C

## 星数曲线

```mermaid
xychart-beta
    title "dathere/qsv 星数(近 23 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-26"]
    y-axis "stars" 3853 --> 4018
    line [3866, 3876, 3885, 3890, 3900, 3915, 3929, 3935, 3945, 3959, 3983, 3994, 3999, 3988, 3997, 4005, 3928, 3929, 3930, 3931, 3932, 3936, 3936]
```

2026-11-27 3,866 → 2026-12-26 3,936（+70）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 low · 依据 README sha `92b1a2c24414` · [字段定义](../../DATASET.md)*
