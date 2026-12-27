# tam159/next-role

⭐ 71 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/tam159/next-role) · [官网](https://next-role.dev) · 个人维护

**多智能体求职工具：定制简历并生成面试准备材料**

NextRole 面向求职者与内部晋升者：上传简历与目标 JD（或 JD URL），多智能体系统执行公司调研、按 JD 重写简历并经 rendercv 输出 PDF、生成自我介绍与逐轮 STAR 故事、按 1 个月/2 周/3 小时生成备战计划与面试当天 cheat sheet。基于 LangChain/LangGraph/DeepAgents 构建，暴露 MCP + A2A；支持对话式流式迭代、运行时切换 LLM。整栈（前端、后端、Postgres、Redis、对象存储、ClickHouse/Dagster/Cube/Superset 分析栈）经 docker compose 运行；shell 工具默认关闭，启用时有人工审批门。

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

- CV+JD 输入生成定制简历 PDF、逐轮面试准备文档与当天 battlecard
- 多智能体系统带长期记忆，支持对话式流式编辑
- 暴露 MCP + A2A，支持运行时切换主/子 agent 模型
- 内置分析栈：ClickHouse 仓库 + Superset 仪表盘与产品问答 analytics agent

## 适用场景

- 针对特定 JD 定制简历并输出 PDF
- 为目标岗位生成逐轮 STAR 故事与备战计划
- 面试前调研目标公司并生成当天速查卡
- 自托管并按用量配额做多人共享部署

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L11: **Upload your CV + a job description. Get a tailored resume PDF, a researched interview-prep doc, and a day-of batt
> L35: Preparing for an interview takes hours of tedious resume tailoring and company research. **NextRole automates the h

## 星数曲线

```mermaid
xychart-beta
    title "tam159/next-role 星数(近 4 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-09", "2026-12-27"]
    y-axis "stars" 68 --> 72
    line [69, 70, 71, 71]
```

2026-11-28 69 → 2026-12-27 71（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `0f6a70ddabc9` · [字段定义](../../DATASET.md)*
