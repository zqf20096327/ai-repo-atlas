# Zafer-Liu/Data-Analysis-Agent

⭐ 2,658 · JavaScript · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/Zafer-Liu/Data-Analysis-Agent) · [官网](sage-agent.online) · 个人维护 · 中文 README

**对话式数据分析助手：自然语言自动生成 SQL、图表与洞察**

基于 Flask 的本地 Web 应用：用户上传 Excel/CSV 或连接 SQL 数据库，以自然语言提问，系统自动发现表结构、生成并执行 SQL、推荐图表并总结分析。支持 6 大类 41 种图表，可导出 Excel/Word/PPT 报告；分析过程经 SSE 实时流式展示。模型侧支持 DeepSeek、OpenAI、AtlasCloud 及任意 OpenAI 兼容 API，可自定义 base_url/model/api_key，本地运行无需云登录。需 Python 3.10+，桌面版 v1.5.0 仍依赖已退役的云登录服务。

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

- 自然语言到 SQL、图表、洞察的自动流水线，SSE 实时流式展示
- 41 种图表类型自动推荐，导出 Excel/Word/PowerPoint
- 支持 OpenAI 兼容 API 与自定义 base_url/model/api_key
- 内置 73 个工具，支持 MCP 扩展、知识库上传与 A2A 子代理

## 适用场景

- 不写 SQL 直接用自然语言查询业务数据库并生成图表
- 上传 Excel/CSV 做趋势、区域、聚类等分析并导出报告
- 搭建本地私有数据分析工作台，接入自选模型 API

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Ask your data. Get SQL, charts, and business insights.
> L122: - Generate SQL
> L171: - DeepSeek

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `55be8468c864` · [字段定义](../../DATASET.md)*
