# Zafer-Liu/Data-Analysis-Agent

⭐ 2,685 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/Zafer-Liu/Data-Analysis-Agent) · [官网](https://sage-agent.online/) · 个人维护 · 中文 README

**自托管对话式数据分析工作台：自然语言生成可核验 SQL、图表与报告**

以 Flask/Web 界面提供的自托管数据分析 Agent（亦名 Sage Agent/智析 Agent）：用户上传 Excel/CSV 或连接 SQLite/MySQL/PostgreSQL/SQL Server 数据库后，用自然语言提问，系统自动生成 SQL、执行查询、从 41 种图表类型中推荐可视化并输出 Excel/Word/PPT 报告；分析过程经 SSE 流式展示。支持离群值处理、K-Means、决策树等统计分析与 MCP 工具扩展、知识库输入、子 Agent 委派（A2A 1.0）。提供 Windows 安装包、ZIP、一键安装脚本与源码克隆四种安装方式，需 Python 3.10+，使用自配的 OpenAI 兼容模型 API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言转 SQL，自动推荐 41 种图表类型并生成分析总结
- 导出 Excel/Word/PPT 报告，支持 13 个斜杠命令控制分析流程
- 多数据源：Excel/CSV 文件与四种 SQL 数据库，MCP 服务器扩展
- 自报 BIRD Mini-Dev 79.0% 执行准确率（self-reported，非官方排名）

## 适用场景

- 上传业务 Excel/CSV 用自然语言做销售趋势与区域分析
- 连接公司 SQL 数据库生成图表和 Word/PPT 分析报告
- 对数据做 K-Means、决策树等统计建模并可视化结果
- 接入 MCP 工具和业务知识库扩展分析能力

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L7:  Sage Agent (智析 Agent, also published as Data Analysis Agent ) is a self-hosted conversational workspace for busines
> L114: No SQL required — just type in plain language:
> L134: - **Databases**: SQLite, MySQL, PostgreSQL, SQL Server

## 星数曲线

```mermaid
xychart-beta
    title "Zafer-Liu/Data-Analysis-Agent 星数(近 23 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2613 --> 2691
    line [2633, 2635, 2621, 2620, 2619, 2620, 2621, 2628, 2638, 2642, 2646, 2649, 2653, 2656, 2658, 2662, 2663, 2667, 2670, 2675, 2678, 2681, 2685]
```

2026-11-26 2,633 → 2026-12-25 2,685（+52）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `b6efc1f729c5` · [字段定义](../../DATASET.md)*
