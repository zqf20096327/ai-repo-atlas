# Zafer-Liu/Data-Analysis-Agent

⭐ 2,697 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/Zafer-Liu/Data-Analysis-Agent) · [官网](https://sage-agent.online/) · 个人维护 · 中文 README

**自托管对话式数据分析 Agent：自然语言转可验证 SQL 与图表**

自托管的对话式数据分析工作区，接入 Excel/CSV/Parquet 文件与 SQLite/MySQL/PostgreSQL/SQL Server 数据库，将自然语言问题转为可核查的 SQL、41 种图表、统计分析（K-Means、决策树、缩尾/截尾处理）、时间序列预测与 Word/Excel/PPT 报告导出。模型侧支持 DeepSeek、OpenAI、AtlasCloud 及任意 OpenAI 兼容 API，可自定义 base_url；支持 MCP 工具扩展、业务知识库上传、子代理与 A2A 端点。README 自报 BIRD Mini-Dev 79.0% 执行准确率并声明非官方排名。默认仅监听 127.0.0.1，暴露网络需配置令牌。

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

- 自然语言生成 SQL 并自动推荐图表、汇总分析
- 41 种图表分 6 大类，支持 Excel/Word/PPT 报告导出
- 多模型接入：DeepSeek/OpenAI/AtlasCloud 与 OpenAI 兼容 API
- MCP 服务器扩展、知识库输入与子代理（A2A 1.0）机制

## 适用场景

- 用中文提问直接得到 SQL、图表和业务解读
- 连接公司数据库生成月度趋势与区域利润分析报告
- 不需要写 SQL 的业务人员自助做数据探索
- 通过 MCP 工具和知识库定制专属分析流程

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L7:  Sage Agent (智析 Agent, also published as Data Analysis Agent ) is a self-hosted conversational workspace for busines
> L124: - Generate SQL
> L173: - DeepSeek

## 星数曲线

```mermaid
xychart-beta
    title "Zafer-Liu/Data-Analysis-Agent 星数(近 25 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2612 --> 2704
    line [2620, 2619, 2620, 2621, 2628, 2638, 2642, 2646, 2649, 2653, 2656, 2658, 2662, 2663, 2667, 2670, 2675, 2678, 2681, 2685, 2688, 2691, 2692, 2696, 2697]
```

2026-12-02 2,620 → 2026-12-31 2,697（+77）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `f76696c3154d` · [字段定义](../../DATASET.md)*
