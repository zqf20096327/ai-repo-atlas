# johnkerl/miller

⭐ 10,074 · Go · NOASSERTION · 推送 2026-12-14 · [GitHub](https://github.com/johnkerl/miller) · [官网](https://miller.readthedocs.io) · 个人维护

**面向 CSV/TSV/JSON 等表格数据的命令行处理工具**

Miller 以类 Unix 工具（awk/sed/cut/join/sort）的方式处理按名称索引的数据，支持 CSV、TSV、JSON、JSON Lines 及位置索引格式，提供字段计算、排序、统计聚合、格式转换等操作。采用流式单遍算法，可处理大于内存的文件；用 Go 编写，编译为单一二进制文件，无运行时依赖。提供跨平台包管理器安装与源码构建。附带 AI agent skill、MCP server 与 llms.txt 文档入口。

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

- 支持 CSV/TSV/JSON/JSON Lines/位置索引多种格式及格式间转换
- 流式单遍处理，可操作超过内存大小的文件
- 用 Go 编写，单一二进制、零运行时依赖
- 提供 AI agent skill、MCP server 与 llms.txt

## 适用场景

- 清洗和准备数据以便导入 R/pandas 等分析工具
- 处理日志文件并转换为 CSV 做统计分析
- 扁平化嵌套 JSON Lines（API 日志、微调数据集）为 CSV
- 数据库查询结果的客户端侧切片与重排

## 场景标签

 · 领域:数据处理/命令行工具

## 证据(README 行号)

> L3: **Miller is like awk, sed, cut, join, and sort for data formats such as CSV, TSV, JSON, JSON Lines, and positionally
> L143: * Miller is written in portable, modern Go, with **zero runtime dependencies**.
> L152: * Miller and AI: the Miller agent skill, MCP server, and llms.txt

## 星数曲线

```mermaid
xychart-beta
    title "johnkerl/miller 星数(近 5 点)"
    x-axis ["2026-12-06", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16"]
    y-axis "stars" 10072 --> 10077
    line [10073, 10074, 10075, 10076, 10074]
```

2026-12-06 10,073 → 2026-12-16 10,074（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `e4236f27d251` · [字段定义](../../DATASET.md)*
