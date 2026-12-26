# NeuraLiying/Awesome-Agent-Harnesses

⭐ 103 · MIT · 推送 2026-12-22 · [GitHub](https://github.com/NeuraLiying/Awesome-Agent-Harnesses) · 个人维护

**面向开发者的 agent harness（agent 循环/工具/记忆/运行时）论文与工程清单**

以"agent = model + harness"为框架组织的策展清单，将 harness 定义为围绕模型的层（循环、工具、记忆、上下文、运行时、安全），并按 harness 组件划分章节：生产级 harness/SDK/框架、有影响力的文章与演讲、agent loop、工具调用、记忆与上下文管理、多智能体编排、领域 harness（代码/网页）、评测、训练等。声称经多重核验，含 235 篇论文与 74 条生产 harness/文章/演讲条目，最后更新于 2026-12-23。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按 harness 组件（循环、工具、记忆、上下文、运行时）组织条目
- 收录 30 个生产级 harness/SDK/框架条目及 44 条文章/演讲
- 引用 LangChain、OpenAI、Anthropic、Karpathy 等来源的 harness 定义
- 声称 235 篇论文 + 74 条生产 harness/文章/演讲，经多重核验

## 适用场景

- 调研 agent harness 领域的论文与工程实践
- 为构建 agent 系统查找按组件分类的参考资料
- 了解 Claude Code/Codex 等生产 harness 的研究定位

## 场景标签

`Agent 框架` `多智能体` `编码 Agent` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L3: A curated, multiply-verified survey of **agent harness** research and engineering — the right level of abstraction f
> L5: **Total: 235 papers · 74 production harnesses / essays / talks · last updated 2026-12-23**
> L23: The agent loop is therefore a *component* of the harness — its core execution mechanism — not a peer of it. This li

## 星数曲线

```mermaid
xychart-beta
    title "NeuraLiying/Awesome-Agent-Harnesses 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-12-09", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 96 --> 104
    line [97, 98, 99, 100, 102, 103, 103]
```

2026-11-27 97 → 2026-12-26 103（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `bdcc9f5c0231` · [字段定义](../../DATASET.md)*
