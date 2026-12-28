# ThomasLangbroek/frugal

⭐ 41 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/ThomasLangbroek/frugal) · [官网](https://thomaslangbroek.github.io/frugal/) · 个人维护

**Claude Code 成本优化路由插件：子任务分派到最便宜的可用模型**

作为 Claude Code 插件运行，由一个路由 skill、六个 agent 定义和两个 hooks 组成，无框架与运行时。机制：主模型按决策表把子任务路由到确定性工具或 Haiku/Sonnet/Opus 分层 worker，仅在验证失败时升级到更高层；SubagentStop hook 记录 jsonl 指标，生成按层成本与节省估算报告。限制：定价需手动维护，无合成评测框架，路由策略本质上是提示词级别、靠 hooks 强制执行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五级执行阶梯：确定性工具→Haiku→Sonnet→Opus→主模型→Fable 升级上限
- 验证优先的升级规则：有确定性检查则运行，worker 自报 ESCALATE 仅作参考
- 三层强制机制：策略注入、内联探索预算、昂贵层 spawn 拦截
- SubagentStop hook 记录逐次 jsonl 指标，/frugal:router-stats 输出成本与节省报告

## 适用场景

- 降低 Claude Code 长会话的 token 开销
- 团队按预算上限控制每个会话的花费
- 通过状态栏查看会话与累计节省金额

## 场景标签

`编码 Agent` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: A cost-optimised agent router for Claude Code. Frugal teaches the main loop to send every sub-task to the cheapest e
> L11: The expensive reasoning model plans and judges; commodity work (locating files, extracting data, mechanical edits) 

## 星数曲线

```mermaid
xychart-beta
    title "ThomasLangbroek/frugal 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-28"]
    y-axis "stars" 40 --> 42
    line [41, 41]
```

2026-11-29 41 → 2026-12-28 41（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `dd49e0b6791c` · [字段定义](../../DATASET.md)*
