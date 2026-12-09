# Francis1998/agentic-career-search

⭐ 102 · Python · 推送 2026-12-07 · [GitHub](https://github.com/Francis1998/agentic-career-search) · [官网](https://github.com/Francis1998/agentic-career-search#why-this-exists) · 个人维护

**求职发现后端：抓取职位、可解释打分、简历匹配与追踪**

FastAPI 后端服务，通过 119 个 ATS 与招聘板适配器（Greenhouse、Lever、Workday 等）抓取公开职位，对每条职位进行确定性打分并记录决策依据，支持定时调度、薪资年化过滤、申请状态追踪、面试与联系人管理，以及简历-职位匹配（254 项技能词库）。提供 CSV/JSONL/Atom 导出和只读 MCP 服务器供 AI 助手查询；GPT/Claude/Gemini/Kimi 适配器仅提供可选摘要，核心不依赖任何 LLM。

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

- 119 个 ATS 与招聘板适配器，统一适配器契约
- 每条职位存储分数、优先级、匹配词与决策依据（trace.json）
- 简历匹配：matched/missing 技能、可解释分数，简历不落盘
- 只读 MCP 服务器提供 14 个工具，支持 Claude Desktop/Code、VS Code、Cursor

## 适用场景

- 按条件持续抓取并过滤公开职位（薪资、远程、分数）
- 用简历文本对职位流排序并查看缺口技能
- 追踪申请状态、面试轮次与回复率分析
- 在 Claude Code 等 AI 助手中查询职位流与分数原因

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L5: **An agentic job-discovery backend that explains every decision.** Point it at public
> L52: - **can't tell what fits *you*** → `POST /jobs/match` ranks the captured feed against your
> L59: - **depends on one LLM** → provider adapters for GPT, Claude, Gemini and Kimi can

## 星数曲线

```mermaid
xychart-beta
    title "Francis1998/agentic-career-search 星数(近 3 点)"
    x-axis ["2026-11-10", "2026-11-14", "2026-12-09"]
    y-axis "stars" 100 --> 103
    line [101, 102, 102]
```

2026-11-10 101 → 2026-12-09 102（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `c0b61067c347` · [字段定义](../../DATASET.md)*
