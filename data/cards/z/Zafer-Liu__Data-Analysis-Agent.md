# Zafer-Liu/Data-Analysis-Agent

⭐ 2,681 · JavaScript · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/Zafer-Liu/Data-Analysis-Agent) · [官网](sage-agent.online) · 个人维护 · 中文 README

**对话式数据分析 Agent：自然语言生成 SQL、图表与商业洞察报告**

基于 Flask 的本地 Web 应用，用户上传 Excel/CSV 或连接 SQL 数据库后，用自然语言提问，系统自动完成模式发现、SQL 生成、查询执行、图表推荐与分析总结，全程经 SSE 流式可见。支持 6 大类 41 种图表，导出 Excel/Word/PowerPoint；接入 DeepSeek/OpenAI 等 OpenAI 兼容 API（自定义 base_url/key）；可扩展 MCP 工具、业务知识库与子代理（A2A 1.0）。提供 Windows 安装包、ZIP、一键脚本与源码四种安装方式，需 Python 3.10+ 并自配模型 API key。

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

- 自然语言到 SQL→图表→洞察的自动化流程，SSE 流式展示中间步骤
- 41 种图表（对比/时间/分布/地理/关系/占比 6 大类）自动推荐
- 支持 Excel/CSV 上传及 SQLite/MySQL/PostgreSQL/SQL Server 连接
- MCP 服务器扩展、业务知识库输入与有界子代理（A2A 1.0）

## 适用场景

- 不用写 SQL，直接对业务数据提问拿到图表和结论
- 把分析结果一键导出为 Excel/Word/PPT 交付物
- 连接公司数据库做销售趋势、区域利润等常规分析

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Ask your data. Get SQL, charts, and business insights.
> L114: No SQL required — just type in plain language:
> L169: Supports the following model providers:

## 星数曲线

```mermaid
xychart-beta
    title "Zafer-Liu/Data-Analysis-Agent 星数(近 23 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 2613 --> 2687
    line [2627, 2633, 2635, 2621, 2620, 2619, 2620, 2621, 2628, 2638, 2642, 2646, 2649, 2653, 2656, 2658, 2662, 2663, 2667, 2670, 2675, 2678, 2681]
```

2026-11-25 2,627 → 2026-12-24 2,681（+54）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `28abb9ec5fb1` · [字段定义](../../DATASET.md)*
