# Zafer-Liu/Data-Analysis-Agent

⭐ 2,692 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/Zafer-Liu/Data-Analysis-Agent) · [官网](https://sage-agent.online/) · 个人维护 · 中文 README

**自托管 AI 数据分析工作台：自然语言生成可验证 SQL、图表与报告**

自托管的对话式数据分析工作台（Sage Agent），面向不写 SQL 的业务用户：上传 Excel/CSV 或连接 SQLite/MySQL/PostgreSQL/SQL Server 数据库，以自然语言提问后自动生成 SQL、执行查询、推荐图表并总结分析；支持 41 种图表、统计与聚类建模、时间序列预测，可导出 Excel/Word/PPT 报告。模型经 OpenAI 兼容 API 接入（DeepSeek/OpenAI/AtlasCloud 等），支持本地 MCP 服务器扩展、知识库输入与子代理（A2A）调度。README 自报 BIRD Mini-Dev 79.0% 执行准确率，并注明为自报结果而非官方排名。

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

- 自然语言到可验证 SQL 的完整分析链路，过程经 SSE 实时流式展示
- 41 种图表类型（6 大类）自动推荐，支持 Excel/Word/PPT 导出
- 支持 OpenAI 兼容 API 与本地兼容服务，自定义 base_url/model/api_key
- MCP 工具扩展、业务知识库输入与 A2A 1.0 子代理调用

## 适用场景

- 用日常语言查询公司销售数据并生成趋势图表
- 连接 MySQL/PostgreSQL 数据库做区域利润等业务分析
- 把分析结果一键导出成 Word/PPT 汇报材料
- 通过 slash 命令做缺失值填补、异常值处理等统计操作

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L7:  Sage Agent (智析 Agent, also published as Data Analysis Agent ) is a self-hosted conversational workspace for busines
> L49: |**Ask in plain language**|Turn a business question into SQL, a chart, and an explanation.|
> L53: |**Choose your model**|Connect OpenAI-compatible APIs or discover compatible local services.|

## 星数曲线

```mermaid
xychart-beta
    title "Zafer-Liu/Data-Analysis-Agent 星数(近 24 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 2612 --> 2699
    line [2621, 2620, 2619, 2620, 2621, 2628, 2638, 2642, 2646, 2649, 2653, 2656, 2658, 2662, 2663, 2667, 2670, 2675, 2678, 2681, 2685, 2688, 2691, 2692]
```

2026-11-29 2,621 → 2026-12-28 2,692（+71）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `48d2cbb8cd13` · [字段定义](../../DATASET.md)*
