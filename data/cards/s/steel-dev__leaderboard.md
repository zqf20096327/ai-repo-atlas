# steel-dev/leaderboard

⭐ 50 · TypeScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/steel-dev/leaderboard) · [官网](https://leaderboard.steel.dev) · 组织维护

**浏览器 AI agent 公开基准评测排行榜参考**

由 Steel.dev 维护的开放参考榜单，汇总浏览器 agent、计算机使用系统与编程 agent 在公开基准上的评测结果，覆盖 Odysseys、WebVoyager、BrowseComp、WebArena、SWE-bench Verified、OSWorld、GAIA 等十余个基准。每条结果链接到原始报告（论文、博客或官方榜单），并区分 Agent/Model/Mixed 三种评测范围，提醒不同基准分数不可互比。README 本身仅展示各基准前五名，完整排名与方法论在 leaderboard.steel.dev 站点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 汇总 14 个基准的当前前五名结果，含条目数统计
- 每条分数链接到原始报告来源
- 按 Agent/Model/Mixed 三类评测范围组织条目
- 明确声明不同基准间分数不可横向比较

## 适用场景

- 选型时查找浏览器 agent 在公开基准上的成绩
- 跟进各厂商模型在 computer-use 任务上的评测结果
- 为自研 agent 结果寻找对标基准与来源链接

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: Open reference for evaluating AI browser agents, computer-use systems, and coding agents across the public benchmark
> L241: - **Within-benchmark only.** Scores measure different things on different benchmarks; don't compare a WebVoyager n
> L243: - **Scope matters.** _Agent_ pages reflect full system setups (model + tools + policy). _Model_ pages emphasize ba

## 星数曲线

```mermaid
xychart-beta
    title "steel-dev/leaderboard 星数(近 4 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-12-16", "2026-12-18"]
    y-axis "stars" 47 --> 51
    line [48, 49, 50, 50]
```

2026-11-19 48 → 2026-12-18 50（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `9e4dc7290cb4` · [字段定义](../../DATASET.md)*
