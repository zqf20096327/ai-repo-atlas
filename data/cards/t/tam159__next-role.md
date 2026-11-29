# tam159/next-role

⭐ 69 · Python · MIT · 推送 2026-11-15 · [GitHub](https://github.com/tam159/next-role) · [官网](https://next-role.dev) · 个人维护

**面向求职者的多 Agent 系统：定制简历、公司调研与面试准备**

NextRole 是一个求职准备的 GenAI 应用：用户上传简历和目标职位描述（或 JD 链接），多 Agent 系统生成定制简历 PDF（rendercv 渲染）、基于实时网络检索的公司与岗位匹配分析、分轮次的 STAR 面试准备文档和面试当日速查卡。支持多轮对话迭代修改，内置文件工作区，并可通过应用内配置对话框在运行时切换主/子 Agent 模型。全栈（前端、后端、Postgres、Redis、对象存储、ClickHouse/Dagster/Cube/Superset 分析栈）通过 Docker 运行；LLM 调用需用户提供 API key，支持自托管与多用户配额限制。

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

- 简历按 JD 与公司调研改写并渲染为可再编辑的 PDF
- 多轮对话流式迭代修改产物，各文件由对应 Agent 负责
- 应用内对话框在运行时切换主/子 Agent 模型，支持本地端点
- 内置分析栈与第二个 Agent，用图表回答产品用量、成本等问题

## 适用场景

- 投递前把简历按具体 JD 定制改写
- 面试前生成逐轮次的 STAR 故事与速查卡
- 内部晋升或跳槽前做公司背景调研
- 自托管并用量化额度控制团队共享部署

## 场景标签

`多智能体` `AI 写作` · 领域:Agent 开发

## 证据(README 行号)

> L11: **Upload your CV + a job description. Get a tailored resume PDF, a researched interview-prep doc, and a day-of batt
> L35: Preparing for an interview takes hours of tedious resume tailoring and company research. **NextRole automates the h
> L43: - 💬 **Iterate by chatting** — "add a 4th round", "add React to my skills" — streaming multi-turn edits, with the ri

## 星数曲线

```mermaid
xychart-beta
    title "tam159/next-role 星数(近 8 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-15", "2026-11-25", "2026-11-29"]
    y-axis "stars" 61 --> 70
    line [62, 63, 64, 62, 67, 68, 69, 69]
```

2026-10-27 62 → 2026-11-29 69（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `082d45fe200a` · [字段定义](../../DATASET.md)*
