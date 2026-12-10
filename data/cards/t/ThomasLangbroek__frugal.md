# ThomasLangbroek/frugal

⭐ 41 · Python · MIT · 推送 2026-11-23 · [GitHub](https://github.com/ThomasLangbroek/frugal) · [官网](https://thomaslangbroek.github.io/frugal/) · 个人维护

**Claude Code 的成本优化路由插件：子任务分级派给更便宜的模型**

以 Claude Code 插件形式分发，由一个路由技能、五个 agent 定义和两个 hook 组成，无框架、无运行时、无 API key。主模型按决策表把子任务派给确定性工具、Haiku/Sonnet worker，仅在校验失败后逐级升级；hook 提供策略注入、内联探索预算、昂贵档位拦截与可选会话预算控制，SubagentStop hook 本地记录 jsonl 指标并生成按档位的成本报告。仅支持 Claude Code，多提供商只是文档配方；升级事件不计入指标。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 决策表路由：确定性工具 → Haiku → Sonnet → 主模型 → Fable 升级链
- 四层强制执行：策略注入、内联搜索预算、昂贵档位 hook 拦截、FRUGAL_BUDGET_USD 预算恒温器
- 本地 jsonl 指标与 /frugal:router-stats 成本报告（按档位与估算节省）
- 指标仅存本地（模型名、token 数、金额），不含提示词内容与遥测

## 适用场景

- 降低 Claude Code 会话中机械性子任务的模型开销
- 为会话设置美元预算并在 80%/100% 分级提醒与确认
- 团队按真实使用数据审查委派率与档位组合并调整路由表

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: A cost-optimised agent router for Claude Code. Frugal teaches the main loop to send every sub-task to the cheapest e
> L11: The expensive reasoning model plans and judges; commodity work (locating files, extracting data, mechanical edits) 

## 星数曲线

```mermaid
xychart-beta
    title "ThomasLangbroek/frugal 星数(近 5 点)"
    x-axis ["2026-11-11", "2026-11-15", "2026-11-16", "2026-11-26", "2026-12-10"]
    y-axis "stars" 37 --> 42
    line [38, 39, 40, 41, 41]
```

2026-11-11 38 → 2026-12-10 41（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `dc15c0fa8002` · [字段定义](../../DATASET.md)*
