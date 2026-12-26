# tam159/next-role

⭐ 71 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/tam159/next-role) · [官网](https://next-role.dev) · 个人维护

**多 Agent 求职助手：按 JD 定制简历并生成面试准备材料**

面向求职者与内部晋升者的多 Agent 应用：输入 CV 与目标 JD（或 JD URL），由分工的 AI Agent 团队完成公司调研、按 JD 重写简历并经 rendercv 渲染为 PDF、生成逐轮 STAR 面试故事与当日速查卡、按 1 个月/2 周/3 小时生成时间盒学习计划。技术栈为 LangChain/LangGraph/DeepAgents，暴露 MCP 与 A2A，支持运行时切换 LLM；前后端、Postgres、Redis、对象存储及 ClickHouse/Dagster/Cube/Superset 分析栈经 Docker Compose 运行，全部栈支持自托管，另有托管站点 app.next-role.dev。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 简历按 JD 重写并以 rendercv 渲染为可再编辑的 PDF
- 多 Agent 系统：公司调研、简历定制、逐轮面试辅导、当日速查卡
- 支持运行时切换主 Agent 与子 Agent 的 LLM 模型（含本地/免费选项）
- 暴露 MCP 与 A2A 协议；带 ClickHouse+Dagster+Cube+Superset 分析栈与产品问答 Agent

## 适用场景

- 投递前把简历定制到具体 JD 与目标公司
- 为外申或内部晋升生成结构化面试准备计划
- 自托管部署并向团队提供共享的求职准备工具

## 场景标签

`多智能体` `AI 写作` · 领域:Agent 开发

## 证据(README 行号)

> L11: **Upload your CV + a job description. Get a tailored resume PDF, a researched interview-prep doc, and a day-of batt
> L35: Preparing for an interview takes hours of tedious resume tailoring and company research. **NextRole automates the h
> L74: The whole stack — frontend, backend, Postgres, Redis, S3-compatible object storage, and an analytics stack (ClickHo

## 星数曲线

```mermaid
xychart-beta
    title "tam159/next-role 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-09", "2026-12-26"]
    y-axis "stars" 68 --> 72
    line [69, 70, 71, 71]
```

2026-11-27 69 → 2026-12-26 71（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `71f26bfce71f` · [字段定义](../../DATASET.md)*
