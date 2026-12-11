# agentfirsthq/jobsearchos

⭐ 4 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/agentfirsthq/jobsearchos) · 组织维护

**自托管 AI 求职助手：找工作、评分、改简历、管申请**

开源自托管的求职助手与申请追踪系统：通过 jobtrawl 从 28 个求职板和 Greenhouse/Lever/Ashby/Workable 等公司招聘页收集职位，先用硬过滤再用 LLM 评分规则（1–5 分含理由），按职位生成简历与求职信（Markdown/PDF，不虚构事实），以 CRM 形式追踪申请、跟进和面试准备。每个 UI 动作同时是 MCP 工具，Claude/Cursor 等 MCP 客户端可代为执行，用户在 Web UI 审批。单 Docker 容器加 SQLite 本地存储；LLM 可选，无 key 时用启发式评分。不自动提交申请，仅自动填表由用户按下提交。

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

- 28 个求职板与公司招聘页职位收集，合并去重并标记关闭/幽灵职位
- LLM 评分规则（角色/资历/技术栈/地点/薪资）加硬过滤双阶段匹配
- 每个 UI 动作均为 MCP 工具，可由 Claude、Cursor、Codex 等客户端驱动
- LLM 可选：无 API key 时仍以启发式分数收集与排序职位

## 适用场景

- 让 AI agent 替我筛选职位、定制简历、准备申请材料，我在 UI 里审批
- 把整个求职流程（漏斗、跟进、面试准备、offer 对比）在一个 CRM 里管理
- 在不把数据交给云厂商的前提下自托管求职追踪工具

## 场景标签

`AI 助手` `工作流自动化` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: **JobSearchOS is an open-source, self-hosted AI job search assistant and job application tracker.** It finds jobs on
> L10: - **Match.** Hard filters from your profile, then an LLM rubric (role, seniority, stack, location, salary, company)
> L54: The LLM is optional. Without `LLM_API_KEY`, jobs are still collected and ranked by the heuristic score, and LLM sco

## 星数曲线

```mermaid
xychart-beta
    title "agentfirsthq/jobsearchos 星数(近 3 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-09 3 → 2026-12-11 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `067bf68e4fbf` · [字段定义](../../DATASET.md)*
