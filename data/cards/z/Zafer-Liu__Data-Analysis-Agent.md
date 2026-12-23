# Zafer-Liu/Data-Analysis-Agent

⭐ 2,678 · JavaScript · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/Zafer-Liu/Data-Analysis-Agent) · [官网](sage-agent.online) · 个人维护 · 中文 README

**对话式数据分析助手：自然语言生成 SQL、图表与业务洞察**

基于 Python/Flask/Plotly 的对话式数据分析工作台：上传 Excel/CSV 或连接 SQLite/MySQL/PostgreSQL/SQL Server 后，用自然语言提问即可自动完成 SQL 生成、查询执行、图表推荐（41 种图型）与结果总结，过程经 SSE 实时流式呈现。支持 DeepSeek/OpenAI/AtlasCloud 等任意 OpenAI 兼容 API（自定义 base_url/key），可扩展 MCP 工具、业务知识库、子代理（A2A）与飞书多维表格集成，并导出 Excel/Word/PPT 报告。提供 Windows 安装包、ZIP、一键脚本与源码四种安装方式，本地运行无需云登录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言自动生成 SQL、推荐图表并输出分析总结（41 种图型、6 大类）
- 支持 Excel/CSV 上传与 4 种 SQL 数据库连接，DuckDB/Spark 规划中
- 接入 DeepSeek/OpenAI/AtlasCloud 及任意 OpenAI SDK 兼容 API，支持本地服务发现
- 支持 MCP 服务器、子代理（A2A 1.0）、13 个斜杠命令与 Word/PPT/Excel 导出

## 适用场景

- 把销售/运营表格用自然语言提问直接变成趋势图和洞察
- 不写 SQL 完成区域利润对比、订单量趋势等业务查询
- 把分析结果导出为格式化的 Word 报告或 PPT 演示
- 通过 MCP 工具和业务知识库扩展专属分析流程

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L49: |**Ask in plain language**|Turn a business question into SQL, a chart, and an explanation.|
> L53: |**Choose your model**|Connect OpenAI-compatible APIs or discover compatible local services.|
> L169: Supports the following model providers:

## 星数曲线

```mermaid
xychart-beta
    title "Zafer-Liu/Data-Analysis-Agent 星数(近 23 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 2614 --> 2683
    line [2628, 2627, 2633, 2635, 2621, 2620, 2619, 2620, 2621, 2628, 2638, 2642, 2646, 2649, 2653, 2656, 2658, 2662, 2663, 2667, 2670, 2675, 2678]
```

2026-11-24 2,628 → 2026-12-23 2,678（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `0eb3eef02d30` · [字段定义](../../DATASET.md)*
