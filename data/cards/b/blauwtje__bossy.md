# blauwtje/bossy

⭐ 15 · JavaScript · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/blauwtje/bossy) · [官网](https://blauwtje.github.io/bossy/) · 个人维护

**Claude Code 插件：按任务难度在 Sonnet/Opus 间路由，降低编码成本**

一个 Claude Code 插件，以 orchestrator agent 拆解用户请求：简单子任务由会话当前模型（如 Sonnet）完成，仅困难部分调用 Opus，并按任务给出最低模型档位（judgment floor 为 Opus medium）。提供 /bossy:orchestrate、spec、build、gain 等命令与状态栏费用显示，含 off/lite/full 三档模式。仅支持 Claude Code，依赖 git 和 node 22+，通过插件市场安装，Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- orchestrator 拆分请求并为每个 worker 选择适配的最便宜模型
- 5 个 agent 分工：orchestrator/researcher/builder/checker/reviewer
- 状态栏显示会话成本与最近一轮费用（按牌价估算）
- /bossy:gain 输出按模型统计的花费报告

## 适用场景

- 在 Claude Code 中用 Sonnet 处理常规编码任务、Opus 只做难点
- 按模型查看会话花费并控制支出
- 把请求转成带检查项的计划并逐步执行

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L64: 1. **You ask.** `/bossy:orchestrate fix the login bug`
> L85: |`/bossy:orchestrate`|Leads one request on your session's model and gives each worker the cheapest model that fits|
> L96: |orchestrator|The boss: splits the work, picks a model|

## 星数曲线

```mermaid
xychart-beta
    title "blauwtje/bossy 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-24"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-16 15 → 2026-12-24 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `53aa0af3fcf8` · [字段定义](../../DATASET.md)*
