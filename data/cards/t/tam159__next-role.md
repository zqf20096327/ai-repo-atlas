# tam159/next-role

⭐ 70 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/tam159/next-role) · [官网](https://next-role.dev) · 个人维护

**多 Agent 求职工具：按 JD 定制简历并生成面试准备方案**

NextRole 是一个上传简历与职位描述（或 JD URL）后产出定制简历 PDF、公司调研文档、逐轮面试准备材料与当天战斗卡的 Web 应用，由多 Agent 系统驱动并带长期记忆，支持对话式迭代编辑。技术栈为 Python 后端 + Next.js/React 前端，基于 LangChain/LangGraph/DeepAgents 构建，暴露 MCP + A2A。整栈（含 Postgres、Redis、对象存储与 ClickHouse/Dagster/Cube/Superset 分析栈）通过 Docker Compose 运行；LLM 模型可在应用内配置切换，支持免费/本地选项。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 Agent 协作生成定制简历 PDF（rendercv 渲染，可再编辑）
- 粘贴 JD URL 自动提取职位信息；实时联网做公司与岗位调研
- Agent shell 工具默认关闭，启用时有人工审批门与可选 E2B/自托管沙箱
- 内置 ClickHouse+dbt+Cube+Superset 分析栈与产品问答分析 Agent

## 适用场景

- 投递前把简历按具体 JD 和公司调研结果重写
- 为外聘或内部晋升生成分轮次面试准备与速查卡
- 在限定时间内（1 个月/2 周/3 小时）生成备考计划
- 通过对话追加修改如'加第 4 轮'、'技能里加 React'

## 场景标签

`多智能体` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L11: **Upload your CV + a job description. Get a tailored resume PDF, a researched interview-prep doc, and a day-of batt
> L24: LangGraph
> L74: The whole stack — frontend, backend, Postgres, Redis, S3-compatible object storage, and an analytics stack (ClickHo

## 星数曲线

```mermaid
xychart-beta
    title "tam159/next-role 星数(近 6 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-15", "2026-11-25", "2026-11-30", "2026-12-06"]
    y-axis "stars" 61 --> 71
    line [62, 67, 68, 69, 70, 70]
```

2026-11-06 62 → 2026-12-06 70（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `012823a866d6` · [字段定义](../../DATASET.md)*
