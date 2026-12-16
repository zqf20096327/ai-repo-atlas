# Zafer-Liu/Data-Analysis-Agent

⭐ 2,656 · JavaScript · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/Zafer-Liu/Data-Analysis-Agent) · [官网](sage-agent.online) · 个人维护 · 中文 README

**对话式数据分析助手：自然语言生成 SQL、图表与商业洞察**

基于 Flask 与 Plotly 的 Web 应用：上传 Excel/CSV 或连接 SQLite/MySQL/PostgreSQL/SQL Server，用自然语言提问后自动生成 SQL、查询数据、推荐图表并总结分析。支持 6 大类 41 种图表、异常值处理、K-Means、决策树等分析功能，可导出 Excel/Word/PPT 报告。分析过程通过 SSE 流式展示；支持 MCP 工具扩展、业务知识库上传与 A2A 子代理调用。需自配模型 API Key；v1.5.0 及以上的桌面包本地运行无需云登录，旧版安装器依赖已停用的云登录服务。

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

- 自然语言自动生成 SQL、图表与分析总结，SSE 流式展示过程
- 41 种图表类型的自动推荐系统与 Word/Excel/PPT 导出
- 支持 DeepSeek、OpenAI、AtlasCloud 及任意 OpenAI SDK 兼容 API
- MCP 服务器扩展、知识库输入与 A2A 1.0 子代理

## 适用场景

- 不用写 SQL，直接对话查询业务数据库并生成报表
- 上传销售 Excel 表格做趋势与区域分析
- 导出格式化 Word/PPT 报告用于业务汇报
- 接入 MCP 工具或飞书多维表格扩展分析流程

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L56: |**Ask in plain language**|Turn a business question into SQL, a chart, and an explanation.|
> L109: No SQL required — just type in plain language:
> L164: Supports the following model providers:

## 星数曲线

```mermaid
xychart-beta
    title "Zafer-Liu/Data-Analysis-Agent 星数(近 22 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 2616 --> 2659
    line [2643, 2645, 2644, 2630, 2628, 2627, 2628, 2627, 2633, 2635, 2621, 2620, 2619, 2620, 2621, 2628, 2638, 2642, 2646, 2649, 2653, 2656]
```

2026-11-17 2,643 → 2026-12-16 2,656（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `3e7413ecae7f` · [字段定义](../../DATASET.md)*
