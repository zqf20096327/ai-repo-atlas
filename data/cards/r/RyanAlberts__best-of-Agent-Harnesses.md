# RyanAlberts/best-of-Agent-Harnesses

⭐ 1,697 · Python · CC-BY-SA-4.0 · 推送 2026-12-06 · [GitHub](https://github.com/RyanAlberts/best-of-Agent-Harnesses) · [官网](https://ryanalberts.github.io/best-of-Agent-Harnesses/) · 个人维护

**AI agent harness 排名清单：按周更新 187 个项目并提供选型工具**

按周重新评分的 agent harness（运行时环境）编目清单，收录 187 个项目并按 harness 相关关注点（环境、编排、生命周期、护栏）与 stars/活跃度排序。除清单本身外，提供可检索站点、按能力/自治度/恢复力过滤、选型指南与对 decision 页面、复制即用的模板（AGENTS.md、约 180 行 Python 最小 harness）、分步 playbook，以及 10 个可安装技能用于检查自己的 agent 设置。另提供 MCP server（recommend、pick_harness 等）与 llms.txt/JSON，供 agent 查询选型。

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

- 187 个 harness 项目每周重新评分排名
- MCP server 与 llms.txt/JSON 供 agent 调用 recommend/pick_harness
- 10 个可安装技能：检查指令文件加载、护栏、可达文件、token 花费、tests pass 声明等
- 模板与 playbook：AGENTS.md 通用文件与约 180 行 Python 最小 harness

## 适用场景

- 为我的模型和任务挑选匹配的 agent harness
- 检查我的 coding agent 是否真的通过测试、读了哪些指令文件
- 分析 agent 会话日志找出 token 花费高的习惯

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L3:  🏆&nbsp; Curated list of AI agent harnesses, orchestration frameworks, and harness techniques for reliable agentic s
> L13:  🤖 Agents can query this list — an MCP server (<code>recommend</code>, <code>pick_harness</code>, …), llms.txt &amp
> L23: Better models make harnesses more important: more capabilities mean more failure modes, and production needs retry 

## 星数曲线

```mermaid
xychart-beta
    title "RyanAlberts/best-of-Agent-Harnesses 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 1454 --> 1707
    line [1475, 1495, 1504, 1512, 1516, 1518, 1523, 1533, 1544, 1555, 1564, 1569, 1579, 1586, 1598, 1620, 1624, 1627, 1630, 1633, 1641, 1657, 1667, 1674, 1678, 1686, 1686]
```

2026-11-08 1,475 → 2026-12-08 1,686（+211）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `279b5f599f1a` · [字段定义](../../DATASET.md)*
