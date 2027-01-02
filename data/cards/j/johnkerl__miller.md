# johnkerl/miller

⭐ 10,083 · Go · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/johnkerl/miller) · [官网](https://miller.readthedocs.io) · 个人维护

**面向 CSV/TSV/JSON 的命令行数据处理工具（mlr）**

Miller 是作用于键值对数据的命令行工具，类比 awk/sed/cut/join/sort，但以命名字段而非整数索引组织数据。支持 CSV、TSV、JSON、JSON Lines 与位置索引格式间的转换与处理，提供过滤、字段计算、排序、统计聚合、格式化输出等操作；流式处理设计使多数操作单条记录在内存即可运行，可处理超出内存大小的文件。用 Go 编写，单二进制、零运行时依赖；可通过各系统包管理器安装或从源码构建。README 还提到 Miller agent skill、MCP server 与 llms.txt。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 处理 CSV/TSV/JSON/JSON Lines/位置索引等多种格式并可相互转换
- 流式处理：多数操作单记录驻留内存，可处理大于 RAM 的文件
- Go 编写的单二进制，零运行时依赖
- 格式感知处理，如 CSV sort/tac 保留表头

## 适用场景

- 对大型 CSV/JSONL 文件做清洗、过滤与统计汇总
- 将嵌套 JSON Lines 日志展平为 CSV 供后续分析
- ETL 管道与数据库查询结果的客户端后处理
- 日志文件筛选子流并导出 CSV

## 场景标签

 · 领域:数据工程/命令行数据处理

## 证据(README 行号)

> L3: **Miller is like awk, sed, cut, join, and sort for data formats such as CSV, TSV, JSON, JSON Lines, and positionally
> L147: * Miller is written in portable, modern Go, with **zero runtime dependencies**.
> L156: * Miller and AI: the Miller agent skill, MCP server, and llms.txt

## 星数曲线

```mermaid
xychart-beta
    title "johnkerl/miller 星数(近 14 点)"
    x-axis ["2026-12-06", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 10072 --> 10084
    line [10073, 10074, 10075, 10076, 10074, 10075, 10076, 10077, 10078, 10079, 10082, 10081, 10083, 10083]
```

2026-12-06 10,073 → 2027-01-02 10,083（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `e610435b1efb` · [字段定义](../../DATASET.md)*
