# Francis1998/agentic-career-search

⭐ 102 · Python · 推送 2026-12-20 · [GitHub](https://github.com/Francis1998/agentic-career-search) · [官网](https://github.com/Francis1998/agentic-career-search#why-this-exists) · 个人维护

**求职者用的可解释职位发现与申请追踪后端**

面向求职者的 FastAPI 后端：通过 119 个 ATS/招聘板适配器（Greenhouse、Lever、Workday 等）抓取公开职位，对每条职位打分并记录评分理由，提供搜索、CSV/JSONL 导出、Atom 订阅、简历匹配排名、申请阶段追踪、面试与联系人记录、多年期 offer 对比和周期性调度。核心流程确定性运行，无需 API key 或联网；LLM 摘要为可选项，另有只读 MCP 服务器供 Claude Desktop/Code、VS Code、Cursor 查询。不代投申请。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 119 个 ATS/招聘板适配器，每条职位存储 score、rationale 与 raw.agent_decision 可解释决策
- 确定性核心离线运行：装好依赖后无需 Internet、API key 或个人数据
- 只读 MCP 服务器提供 14 个工具，可由 AI 助手查询并解释评分
- 申请追踪含 follow-up 日历、iCalendar 面试日程、Wilson 区间的申请漏斗分析

## 适用场景

- 聚合多个公司招聘板的职位并按我的简历技能匹配度排名
- 追踪从 saved 到 offer 的申请进度并管理面试日程与联系人
- 用 AI 助手直接查询本周最匹配的远程职位及其排名原因
- 对比多年期 offer 的股权归属与风险

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L5: **An agentic job-discovery backend that explains every decision.** Point it at public
> L59: - **depends on one LLM** → provider adapters for GPT, Claude, Gemini and Kimi can

## 星数曲线

```mermaid
xychart-beta
    title "Francis1998/agentic-career-search 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 101 --> 103
    line [102, 102]
```

2026-11-23 102 → 2026-12-22 102（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `0f9a8db5cb2f` · [字段定义](../../DATASET.md)*
