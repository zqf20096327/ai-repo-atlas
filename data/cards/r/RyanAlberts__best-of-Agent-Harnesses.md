# RyanAlberts/best-of-Agent-Harnesses

⭐ 1,801 · Python · CC-BY-SA-4.0 · 推送 2026-12-20 · [GitHub](https://github.com/RyanAlberts/best-of-Agent-Harnesses) · [官网](https://ryanalberts.github.io/best-of-Agent-Harnesses/) · 个人维护

**面向开发者的 187 个 AI agent harness 排名清单与选型资源**

按周更新的 AI agent harness 编目清单，收录 187 个项目，按环境、编排、生命周期、护栏等维度与 star/活跃度排序，并提供按能力、自主度与恢复等级筛选的站点。附 AGENTS.md 模板、逐步 Playbook、180 行 Python 最小 harness 示例，以及 10 个可安装技能：检测 agent 可访问的文件、核验'tests pass'声明、统计 token 花费、拦截危险命令等。另提供 MCP server（recommend/pick_harness）与 llms.txt/JSON 供 agent 查询推荐。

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

- 187 个 harness 条目按周重打分，附能力/自主度/恢复筛选
- 10 个可安装技能：权限探测、护栏测试、token 花费报告、声明核验
- MCP server 与 llms.txt/JSON 接口供 agent 查询推荐
- 模板与 Playbook：统一 AGENTS.md、Claude Code 安全设置、约 180 行最小 harness 示例

## 适用场景

- 为我的模型和任务挑选合适的 agent harness
- 检测我的 coding agent 权限规则是否能拦截危险命令
- 分析 agent 会话日志找出 token 浪费点
- 给团队搭建带权限门与崩溃恢复的最小 agent harness

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L3:  🏆&nbsp; Curated list of AI agent harnesses, orchestration frameworks, and harness techniques for reliable agentic s
> L13:  🤖 Agents can query this list — an MCP server (<code>recommend</code>, <code>pick_harness</code>, …), llms.txt &amp
> L23: Better models make harnesses more important: more capabilities mean more failure modes, and production needs retry 

## 星数曲线

```mermaid
xychart-beta
    title "RyanAlberts/best-of-Agent-Harnesses 星数(近 26 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 1565 --> 1822
    line [1586, 1598, 1620, 1624, 1627, 1630, 1633, 1641, 1657, 1667, 1674, 1678, 1686, 1697, 1721, 1727, 1735, 1738, 1746, 1755, 1764, 1769, 1775, 1781, 1789, 1801]
```

2026-11-24 1,586 → 2026-12-23 1,801（+215）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `7156973aedaf` · [字段定义](../../DATASET.md)*
