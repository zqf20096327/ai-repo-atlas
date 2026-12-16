# RyanAlberts/best-of-Agent-Harnesses

⭐ 1,755 · Python · CC-BY-SA-4.0 · 推送 2026-12-14 · [GitHub](https://github.com/RyanAlberts/best-of-Agent-Harnesses) · [官网](https://ryanalberts.github.io/best-of-Agent-Harnesses/) · 个人维护

**面向 agent 开发者的 187 个 agent harness 排名清单**

以 best-of 格式维护的清单仓库：收录并每周重评分 187 个 AI agent harness 与编排框架，按 harness 相关维度（环境、编排、生命周期、护栏）与 stars/活跃度排序；提供按能力/自主性/恢复力筛选的搜索站点、选型指南与对比页、模板与 playbook（AGENTS.md、权限设置、约 180 行 Python 最小 harness），以及 10 个可安装 skill 用于检查 agent 配置；另含 MCP server（recommend/pick_harness）供 agent 查询选型。面向构建可靠 agent 系统的开发者。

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

- 收录 187 个 agent harness，每周重评分
- 提供 MCP server（recommend/pick_harness）供 agent 查询选型，附 llms.txt 与 JSON
- 10 个可安装 skill：检查 agent 权限、可达文件、tests pass 声明、token 花费等
- 模板与 playbook：统一 AGENTS.md、Claude Code 安全设置、最小 Python harness

## 适用场景

- 为我的模型和任务挑选合适的 coding agent harness
- 检查我的 agent 的护栏是否能拦住危险命令
- 分析我 Claude Code/Codex 会话的 token 花费和坏习惯
- 给团队写一份所有 coding agent 共用的 AGENTS.md

## 场景标签

`精选清单` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  🏆&nbsp; Curated list of AI agent harnesses, orchestration frameworks, and harness techniques for reliable agentic s
> L13:  🤖 Agents can query this list — an MCP server (<code>recommend</code>, <code>pick_harness</code>, …), llms.txt &amp
> L123: _Reader's index: pick by what you want to do, not by category. Tag chips (e.g. `mcp` · `memory` ) next to each row

## 星数曲线

```mermaid
xychart-beta
    title "RyanAlberts/best-of-Agent-Harnesses 星数(近 25 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16"]
    y-axis "stars" 1512 --> 1767
    line [1533, 1544, 1555, 1564, 1569, 1579, 1586, 1598, 1620, 1624, 1627, 1630, 1633, 1641, 1657, 1667, 1674, 1678, 1686, 1697, 1721, 1727, 1735, 1738, 1746]
```

2026-11-17 1,533 → 2026-12-16 1,746（+213）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `b88c60afd1b9` · [字段定义](../../DATASET.md)*
