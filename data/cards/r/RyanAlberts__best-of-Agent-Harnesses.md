# RyanAlberts/best-of-Agent-Harnesses

⭐ 1,817 · Python · CC-BY-SA-4.0 · 推送 2026-12-23 · [GitHub](https://github.com/RyanAlberts/best-of-Agent-Harnesses) · [官网](https://ryanalberts.github.io/best-of-Agent-Harnesses/) · 个人维护

**面向开发者的 AI agent harness 排名清单与选型资源库**

以清单形式收录 187 个 agent harness 与编排框架，按与 harness 关注点（环境、编排、生命周期、护栏）的相关度及 star/活跃度每周重新评分。附 AGENTS.md 模板、分步 Playbook、10 个可安装的技能脚本（检测 agent 可达文件、护栏有效性、token 花费等），并提供 MCP 服务器（recommend/pick_harness）与 llms.txt/JSON 使 agent 可查询选型。选型数据同步生成可筛选的静态站点。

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

- 收录 187 个 agent harness，每周重新评分
- MCP 服务器支持 agent 调用 recommend/pick_harness 选型
- 10 个可安装技能：护栏检测、可达性探测、token 花费报告
- 提供 AGENTS.md 模板、Playbook 与按场景的读者索引

## 适用场景

- 为自己的模型和任务挑选匹配的 agent harness
- 检查 Claude Code/Codex 等编码 agent 的护栏与权限配置
- 分析编码 agent 会话的 token 花费与行为变化
- 让 agent 通过 MCP 自动推荐 harness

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
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 1601 --> 1836
    line [1620, 1624, 1627, 1630, 1633, 1641, 1657, 1667, 1674, 1678, 1686, 1697, 1721, 1727, 1735, 1738, 1746, 1755, 1764, 1769, 1775, 1781, 1789, 1801, 1809, 1817]
```

2026-11-26 1,620 → 2026-12-25 1,817（+197）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `b75354b056d4` · [字段定义](../../DATASET.md)*
