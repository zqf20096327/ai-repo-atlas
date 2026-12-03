# Francis1998/agentic-career-search

⭐ 102 · Python · 推送 2026-11-27 · [GitHub](https://github.com/Francis1998/agentic-career-search) · [官网](https://github.com/Francis1998/agentic-career-search#why-this-exists) · 个人维护

**求职者用的职位发现后端：119 个 ATS 适配器、可解释评分、定时刷新与简历匹配**

以 FastAPI 后端形式提供的职位发现服务：通过 119 个 ATS 与招聘板适配器（Greenhouse、Lever、Workday、Ashby、SmartRecruiters、schema.org JSON-LD）抓取公开职位，每个职位存有确定性评分、匹配词与决策轨迹；提供搜索、CSV/JSONL/Atom 导出、年薪化薪资过滤、简历-职位匹配（简历不落盘）、申请状态跟踪、cron/间隔定时调度，以及只读 MCP 服务器供 AI 助手查询。确定性核心可离线运行，LLM 摘要为可选增强。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 119 个 ATS/招聘板适配器与跨板去重
- 每个职位带确定性评分与决策轨迹（matched terms、rationale、plan steps）
- 只读 MCP 服务器提供 11 个工具，接入 Claude Desktop/Code、VS Code、Cursor
- 简历-职位匹配使用 254 技能别名词库，简历不存储

## 适用场景

- 从多个招聘板聚合职位并按可解释评分筛选
- 定时调度保持职位流新鲜并订阅 Atom feed
- 用简历文本对职位流排序并查看匹配/缺失技能
- 跟踪从 saved 到 offer 的申请流水线

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L5: **An agentic job-discovery backend that explains every decision.** Point it at public
> L30: - **can't be asked about** → a read-only MCP server lets Claude Desktop, Claude Code,
> L165: |Sources|119 adapters (ATS, job boards, vendor-neutral JSON-LD) behind one `CareerSourceAdapter` contract|Supporte

## 星数曲线

```mermaid
xychart-beta
    title "Francis1998/agentic-career-search 星数(近 3 点)"
    x-axis ["2026-10-31", "2026-11-14", "2026-12-03"]
    y-axis "stars" 100 --> 103
    line [101, 102, 102]
```

2026-10-31 101 → 2026-12-03 102（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `a66934ee73d6` · [字段定义](../../DATASET.md)*
