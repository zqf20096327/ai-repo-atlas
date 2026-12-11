# marcusquinn/aidevops

⭐ 484 · Shell · MIT · 推送 2026-12-10 · [GitHub](https://github.com/marcusquinn/aidevops) · [官网](https://www.aidevops.sh) · 个人维护

**OpenCode 插件框架：AI agent 从意图到验证交付的 DevOps 自动化**

以 OpenCode 插件形式提供的 AI DevOps 框架，包含 17 个主 agent、2,250+ 子 agent/skill、110+ 斜杠命令，覆盖软件交付、自主运维、知识沉淀、安全审计等流程。机制上通过按需加载上下文、模型路由分级（simple/standard/thinking）、工作隔离与证据门控来控制 token 消耗与操作风险；Pulse 调度器每 2 分钟派发无头 worker 处理标记 auto-dispatch 的问题。安装通过 Homebrew 或 npm 全局包，依赖 OpenCode 作为运行时。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 17 个主 agent、2,250+ 可寻址子 agent 与 110+ 斜杠命令
- provider 中性的 simple/standard/thinking 三档模型路由
- Pulse 每 2 分钟调度无头 worker，实现 24/7 自主作业
- 内置 secret 管理、提示注入防御与审计轨迹

## 适用场景

- 让 AI agent 自主完成从实现到 PR 验证的完整交付流程
- 团队协作中为人和 agent 提供共享的任务与证据管理
- 定时自动处理仓库中标记为 auto-dispatch 的 issue
- 统一管理多个模型 provider 账户并按限流轮换

## 场景标签

`编码 Agent` `代码审查` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: **aidevops.sh** is an OpenCode
> L167: - **Recommended runtime:** OpenCode; Claude Code and Codex CLI are supported interactive runtimes
> L170: - **Routing:** provider-neutral `simple`, `standard`, and `thinking` workload tiers

## 星数曲线

```mermaid
xychart-beta
    title "marcusquinn/aidevops 星数(近 19 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 449 --> 487
    line [452, 454, 455, 456, 467, 468, 469, 470, 471, 473, 474, 476, 477, 478, 481, 482, 483, 484, 484]
```

2026-11-12 452 → 2026-12-11 484（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `f8c072ae0b13` · [字段定义](../../DATASET.md)*
