# Zafer-Liu/Data-Analysis-Agent

⭐ 2,698 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/Zafer-Liu/Data-Analysis-Agent) · [官网](https://sage-agent.online/) · 个人维护 · 中文 README

**自托管 AI 数据分析工作区：自然语言生成可验证 SQL、图表与报告**

Sage Agent（Data-Analysis-Agent）是一个自托管的对话式数据分析工作区，用户以自然语言提问，系统自动生成 SQL、执行查询、推荐图表并输出分析结论；支持上传 Excel/CSV 及连接 SQLite/MySQL/PostgreSQL/SQL Server 数据库，提供 6 大类 41 种图表、异常值处理/聚类/决策树等统计分析和 Word/Excel/PPT 报告导出，并通过 SSE 流式展示分析过程，可经 MCP 服务器与知识库扩展。模型侧接入 OpenAI 兼容 API，Windows 提供安装包，macOS/Linux 从源码或脚本运行。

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

- 自然语言转 SQL 并流式展示 schema 发现、查询与结果
- 6 大类 41 种图表自动推荐，导出 Excel/Word/PPT 交付物
- 接入任意 OpenAI 兼容 API（DeepSeek/OpenAI/AtlasCloud），支持本地兼容服务
- 支持 MCP 服务器、业务知识库上传与子代理调用（A2A 1.0）

## 适用场景

- 业务人员用日常语言查询销售数据并生成趋势图表
- 数据分析师快速完成异常值处理、聚类与决策树分析
- 生成可直接交付的 Word/PPT 分析报告
- 连接自有 SQL 数据库做对话式 BI 分析

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L7:  Sage Agent (智析 Agent, also published as Data Analysis Agent ) is a self-hosted conversational workspace for busines
> L49: |**Ask in plain language**|Turn a business question into SQL, a chart, and an explanation.|
> L53: |**Choose your model**|Connect OpenAI-compatible APIs or discover compatible local services.|

## 星数曲线

```mermaid
xychart-beta
    title "Zafer-Liu/Data-Analysis-Agent 星数(近 26 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2612 --> 2705
    line [2620, 2619, 2620, 2621, 2628, 2638, 2642, 2646, 2649, 2653, 2656, 2658, 2662, 2663, 2667, 2670, 2675, 2678, 2681, 2685, 2688, 2691, 2692, 2696, 2697, 2698]
```

2026-12-03 2,620 → 2027-01-01 2,698（+78）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `948894166365` · [字段定义](../../DATASET.md)*
