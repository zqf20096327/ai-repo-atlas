# tam159/next-role

⭐ 70 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/tam159/next-role) · [官网](https://next-role.dev) · 个人维护

**求职者的多 agent 助手：改简历、调研公司、生成面试准备材料**

NextRole 是一个自托管的 Web 应用（Python/Next.js），用户上传简历与目标 JD 后，由多 agent 系统生成定制简历 PDF（rendercv 渲染）、公司调研匹配分析、按面试轮次组织的 STAR 故事与准备文档、以及面试当天的一页速查表。支持粘贴 JD URL 自动提取、多轮对话迭代编辑、应用内切换 LLM。全栈（前端、后端、Postgres、Redis、对象存储及 ClickHouse/Dagster/Cube/Superset 分析栈）经 Docker Compose 运行；通过环境变量配置必填的 Google/Tavily/Llama Cloud API key，可选 Bedrock、OpenAI 等替代后端；agent 的 shell 工具默认关闭，开启后带人工审批与沙箱隔离。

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

- 多 agent 系统产出简历 PDF、公司调研、分轮次面试准备与当天速查表
- 粘贴 JD URL 自动提取职位描述，支持多轮对话流式迭代
- 应用内 Configuration 对话框切换主/子 agent 模型，无需重建
- 内置分析栈（ClickHouse/dbt/Cube/Superset）与查询产品自身数据的 analytics agent

## 适用场景

- 把简历改写成贴合某个 JD 的版本并导出 PDF
- 申请前自动调研目标公司并生成匹配分析
- 按 1 个月/2 周/3 小时的时限生成面试准备计划
- 自托管一套带用量配额与多用户认证的求职 agent 服务

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L11: **Upload your CV + a job description. Get a tailored resume PDF, a researched interview-prep doc, and a day-of batt
> L35: Preparing for an interview takes hours of tedious resume tailoring and company research. **NextRole automates the h
> L74: The whole stack — frontend, backend, Postgres, Redis, S3-compatible object storage, and an analytics stack (ClickHo

## 星数曲线

```mermaid
xychart-beta
    title "tam159/next-role 星数(近 6 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-15", "2026-11-25", "2026-11-30", "2026-12-07"]
    y-axis "stars" 61 --> 71
    line [62, 67, 68, 69, 70, 70]
```

2026-11-07 62 → 2026-12-07 70（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `1f05ff0296e1` · [字段定义](../../DATASET.md)*
