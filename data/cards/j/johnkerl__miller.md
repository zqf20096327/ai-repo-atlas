# johnkerl/miller

⭐ 10,074 · Go · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/johnkerl/miller) · [官网](https://miller.readthedocs.io) · 个人维护

**面向 CSV/TSV/JSON 等键值数据的命令行处理工具集**

Miller（mlr）是处理命名索引数据（CSV、TSV、JSON、JSON Lines、位置索引数据）的多功能命令行工具，对标 awk/sed/cut/join/sort 但以键值对为数据结构。支持字段计算、排序、统计聚合、格式转换与美化打印；流式处理单记录驻留内存，可处理超过 RAM 大小的文件。用 Go 编写，零运行时依赖，单一二进制分发。另提供 agent skill、MCP server 与 llms.txt 供 AI 使用。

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

- 处理 CSV/TSV/JSON/JSON Lines 等多种格式并可互相转换
- 流式处理，文件可大于可用 RAM，支持 tail -f 场景
- 提供 agent skill、MCP server 和 llms.txt
- Go 编写，零运行时依赖，单一二进制

## 适用场景

- 清洗和准备数据后再导入 R/pandas
- 处理日志文件并筛选子流转成 CSV
- 扁平化 LLM 调用日志等嵌套 JSONL 便于分析
- 数据库进出数据的客户端侧切片与格式化

## 场景标签

 · 领域:命令行数据处理工具

## 证据(README 行号)

> L3: **Miller is like awk, sed, cut, join, and sort for data formats such as CSV, TSV, JSON, JSON Lines, and positionally
> L141: * Miller is written in portable, modern Go, with **zero runtime dependencies**.
> L150: * Miller and AI: the Miller agent skill, MCP server, and llms.txt

## 星数曲线

```mermaid
xychart-beta
    title "johnkerl/miller 星数(近 3 点)"
    x-axis ["2026-12-06", "2026-12-10", "2026-12-12"]
    y-axis "stars" 10072 --> 10075
    line [10073, 10074, 10074]
```

2026-12-06 10,073 → 2026-12-12 10,074（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `d67735fa1183` · [字段定义](../../DATASET.md)*
