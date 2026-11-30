# RyanAlberts/best-of-Agent-Harnesses

⭐ 1,633 · Python · CC-BY-SA-4.0 · 推送 2026-11-29 · [GitHub](https://github.com/RyanAlberts/best-of-Agent-Harnesses) · [官网](https://ryanalberts.github.io/best-of-Agent-Harnesses/) · 个人维护

**187 个 AI agent harness 的每周更新排名清单与配套技能/模板**

一份策展型 awesome-list：按 harness 关注点（环境、编排、生命周期、护栏）与 stars/活跃度对 187 个 agent harness 排名，每周日重新打分，并提供可搜索站点（按能力、自治度、恢复力过滤）。附 AGENTS.md 模板、Python 最小 harness 示例、分步 playbook，以及 10 个可安装技能用于检测用户自己的 agent 配置（可达文件、声明核验、token 开销）。仓库内置 MCP server（recommend/pick_harness）供 agent 查询选型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | CC-BY-SA-4.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 187 个 agent harness 排名清单，每周重新打分
- MCP server 提供 recommend/pick_harness 选型查询，另附 llms.txt 与 JSON
- 10 个可安装技能：检测 agent 可达范围、核验声明、分析 token 开销
- AGENTS.md 通用模板与约 180 行 Python 最小 harness 示例

## 适用场景

- 为自己的模型和任务挑选合适的 agent harness
- 检测自己仓库里 coding agent 实际加载了哪些指令文件
- 审计 agent 会话的 token/费用去向与失效规则
- 为团队整理统一的 AGENTS.md 项目说明文件

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L3:  🏆&nbsp; Curated list of AI agent harnesses, orchestration frameworks, and harness techniques for reliable agentic s
> L11:  🧩 Skills : 10 installable skills that check your own agent setup, including what it can reach, what it claims, and
> L13:  🤖 Agents can query this list — an MCP server (<code>recommend</code>, <code>pick_harness</code>, …), llms.txt &amp

## 星数曲线

```mermaid
xychart-beta
    title "RyanAlberts/best-of-Agent-Harnesses 星数(近 27 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 1322 --> 1661
    line [1374, 1391, 1404, 1413, 1421, 1430, 1350, 1475, 1495, 1504, 1512, 1516, 1518, 1523, 1533, 1544, 1555, 1564, 1569, 1579, 1586, 1598, 1620, 1624, 1627, 1630, 1633]
```

2026-10-28 1,374 → 2026-11-30 1,633（+259）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `33f2c4692fa5` · [字段定义](../../DATASET.md)*
