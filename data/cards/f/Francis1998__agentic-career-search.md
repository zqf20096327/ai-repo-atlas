# Francis1998/agentic-career-search

⭐ 102 · Python · 推送 2026-12-13 · [GitHub](https://github.com/Francis1998/agentic-career-search) · [官网](https://github.com/Francis1998/agentic-career-search#why-this-exists) · 个人维护

**给求职者的可解释职位发现与录用比较后端**

FastAPI 后端服务，通过 119 个 ATS/招聘板适配器（Greenhouse、Lever、Workday、Ashby、schema.org JSON-LD 等）抓取公开职位，对每个职位给出确定性评分、优先级层级、匹配/缺失技能与决策理由；支持定时调度重跑、CSV/JSONL 导出与 Atom 订阅、简历匹配（简历不存储）、申请追踪与面试联系人记录、四年股权归属与生活成本归一化的 offer 对比 API。提供只读 MCP server 供 AI 助手查询；LLM 摘要为可选功能，确定性核心无需任何 LLM 或 API key，离线 demo 无需联网。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 119 个 ATS/招聘板适配器与确定性可解释评分（分数+理由+plan_steps）
- 读运行状态机、可协作取消与有序事件日志（trace.json）
- 简历匹配、薪资透明化抽取、四年归属/COL 的 offer 对比工作台
- 只读 MCP server 提供 14 个工具，接入 Claude Desktop/Code、VS Code、Cursor

## 适用场景

- 抓取公开招聘板并按可解释评分筛选远程 Python 后端职位
- 把简历与已捕获职位做确定性匹配，查看缺失技能
- 记录申请、面试与联系人，统计各阶段的面试转化率
- 用四年归属与生活成本归一化并排比较多个 offer

## 场景标签

`网页抓取` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L5: **An agentic job-discovery backend that explains every decision.** Point it at public
> L59: - **depends on one LLM** → provider adapters for GPT, Claude, Gemini and Kimi can
> L60:  add optional summaries; the deterministic core runs without any of them.

## 星数曲线

```mermaid
xychart-beta
    title "Francis1998/agentic-career-search 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 101 --> 103
    line [102, 102]
```

2026-11-21 102 → 2026-12-20 102（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `3eb4334276dc` · [字段定义](../../DATASET.md)*
