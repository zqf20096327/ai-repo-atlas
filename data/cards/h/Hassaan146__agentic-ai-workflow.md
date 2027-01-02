# Hassaan146/agentic-ai-workflow

⭐ 17 · Python · 推送 2026-12-29 · [GitHub](https://github.com/Hassaan146/agentic-ai-workflow) · [官网](https://agentic-ai-workflow-vert.vercel.app) · 个人维护

**多智能体工作流编排平台：拆解请求、路由执行、核验并带来源作答**

云优先的多智能体编排产品：将杂乱的用户请求转为结构化、带依赖关系的工作流，经由专职 agent 路由任务，核验结果并展示完整执行轨迹。技术栈为 Next.js 前端 + FastAPI/Pydantic 后端，LangGraph 负责编排，LangChain 作 LLM/工具层，数据库用 Supabase Postgres，部署在 Vercel 与 Render。README 仍处于阶段推进中（Phase 1 设计产物、Phase 2 起步），本地运行通过 PowerShell 脚本启动前后端并配有 CI 验证门。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 将杂乱请求转为结构化、依赖感知的多 agent 工作流
- 结果核验环节与完整执行轨迹展示
- LangGraph 编排 + Groq/Gemini 模型接入
- PowerShell 脚本本地启动与 GitHub Actions CI 验证

## 适用场景

- 把一条模糊需求拆解给多个 AI agent 分工执行
- 需要查看 agent 任务路由与执行轨迹的场景
- 搭建带结果核验的多智能体问答服务

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: Agentic AI Workflow is a cloud-first multi-agent orchestration product. It turns messy user requests into structured
> L13: - Orchestration: LangGraph

## 星数曲线

```mermaid
xychart-beta
    title "Hassaan146/agentic-ai-workflow 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-31 17 → 2027-01-02 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `e4554bdb9801` · [字段定义](../../DATASET.md)*
