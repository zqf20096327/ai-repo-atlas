# johnkerl/miller

⭐ 10,075 · Go · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/johnkerl/miller) · [官网](https://miller.readthedocs.io) · 个人维护

**面向 CSV/JSON 等名称索引数据的命令行处理工具集**

用 Go 编写的命令行工具（可执行文件 mlr），对 CSV、TSV、JSON、JSON Lines 及位置索引数据做键值对级别的处理：字段增删、排序、统计聚合、格式转换、美化打印等。流式处理使多数操作单记录驻留内存，可处理超出 RAM 的文件并用于 tail -f 场景。自称类 awk/sed/cut/join/sort 的组合替代。零运行时依赖，单二进制分发，支持 Linux/macOS/Windows 各包管理器安装及源码构建；另提供 agent skill、MCP server 与 llms.txt。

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

- 支持 CSV/TSV/JSON/JSON Lines/位置索引等多格式输入输出与格式转换
- 流式处理，多数操作单记录驻留内存，可处理大于 RAM 的文件
- 用 Go 编写，零运行时依赖，单二进制可分发运行
- 提供 agent skill、MCP server 与 llms.txt（L154）

## 适用场景

- 清洗、聚合、统计报表等 CSV/JSONL 数据处理
- 日志文件筛选子流并转成 CSV 供后续分析
- 数据库进出数据的客户端侧切片与重格式化
- 展平 LLM 调用日志等嵌套 JSONL 为 CSV

## 场景标签

 · 领域:数据处理/命令行工具

## 证据(README 行号)

> L3: **Miller is like awk, sed, cut, join, and sort for data formats such as CSV, TSV, JSON, JSON Lines, and positionally
> L145: * Miller is written in portable, modern Go, with **zero runtime dependencies**.
> L154: * Miller and AI: the Miller agent skill, MCP server, and llms.txt

## 星数曲线

```mermaid
xychart-beta
    title "johnkerl/miller 星数(近 6 点)"
    x-axis ["2026-12-06", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 10072 --> 10077
    line [10073, 10074, 10075, 10076, 10074, 10074]
```

2026-12-06 10,073 → 2026-12-17 10,074（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `39a9c74504df` · [字段定义](../../DATASET.md)*
