# marcusquinn/aidevops

⭐ 483 · Shell · MIT · 推送 2026-12-08 · [GitHub](https://github.com/marcusquinn/aidevops) · [官网](https://www.aidevops.sh) · 个人维护

**面向开发者的 OpenCode AI DevOps agent 框架与插件**

aidevops.sh 是一个 OpenCode 插件和 AI DevOps 框架，包含 17 个主 agent、2,250+ 子 agent、2,210+ 辅助脚本和 111 个斜杠命令，覆盖从意图到验证结果的工作流程。机制包括按需加载上下文、模型路由分级、安全 Git 工作流、Pulse 定时调度 headless worker、秘密管理与审计。安装方式为 Homebrew 或 npm 全局安装，需配合 OpenCode 运行时使用，Claude Code 与 Codex CLI 亦受支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 17 个主 agent 与 2,250+ 可寻址子 agent/技能/工作流
- Pulse 每 2 分钟调度 headless worker 处理 auto-dispatch issue
- provider-neutral 的 simple/standard/thinking 三级模型路由
- 秘密管理（aidevops secret set）与 prompt-injection 防御、审计追踪

## 适用场景

- 用 AI agent 完成从规划到 PR 与部署的全流程软件交付
- 无人值守的仓库自动运维与定时任务
- 团队内统一 AI 开发工作流与知识沉淀

## 场景标签

`Agent 框架` `编码 Agent` `代码审查` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: **aidevops.sh** is an OpenCode
> L8: workflows, model routing, operational automation, and service integrations for
> L170: - **Routing:** provider-neutral `simple`, `standard`, and `thinking` workload tiers

## 星数曲线

```mermaid
xychart-beta
    title "marcusquinn/aidevops 星数(近 20 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-08"]
    y-axis "stars" 437 --> 486
    line [441, 445, 451, 452, 454, 455, 456, 467, 468, 469, 470, 471, 473, 474, 476, 477, 478, 481, 482, 482]
```

2026-11-08 441 → 2026-12-08 482（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `c646ff1596d8` · [字段定义](../../DATASET.md)*
