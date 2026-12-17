# marcusquinn/aidevops

⭐ 488 · Shell · MIT · 推送 2026-12-17 · [GitHub](https://github.com/marcusquinn/aidevops) · [官网](https://www.aidevops.sh) · 个人维护

**面向开发者的 OpenCode 插件式 AI DevOps 自动化框架**

aidevops.sh 是一个 OpenCode 插件与 AI DevOps 框架，通过 17 个主 agent、2,250+ 子 agent、2,218 个辅助脚本与 111 条斜杠命令，把意图到验证结果的工作流串联起来。机制包括按需加载上下文、模型路由分层（simple/standard/thinking）、敏感信息隔离、操作门控、Pulse 定时调度无头 worker 自动分派任务，以及仓库内的任务/证据/决策持久化。默认运行时为 OpenCode 2，支持 Claude Code 与 Codex CLI 作为交互运行时，通过 Homebrew 或 npm 全局安装。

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

- 17 个主 agent、2,250+ 可寻址子 agent 与 111 条斜杠命令
- Pulse 每 2 分钟调度 worker，自动分派带 auto-dispatch 标签的 issue
- provider 中立的 simple/standard/thinking 三层工作负载路由
- 沙箱后端：Apple container（可选）与 Firecracker Linux KVM（探测）

## 适用场景

- 把描述的需求通过 /full-loop 交给 agent 实现并交付 PR
- 在多个仓库上配置无人值守的自动任务与例行作业
- 为团队统一 agent 约定、密钥管理与 Git 安全工作流

## 场景标签

`编码 Agent` `工作流自动化` `代码审查` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: **aidevops.sh** is an OpenCode
> L203: - **Recommended runtime:** OpenCode; Claude Code and Codex CLI are supported interactive runtimes
> L206: - **Routing:** provider-neutral `simple`, `standard`, and `thinking` workload tiers

## 星数曲线

```mermaid
xychart-beta
    title "marcusquinn/aidevops 星数(近 20 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 465 --> 490
    line [467, 468, 469, 470, 471, 473, 474, 476, 477, 478, 481, 482, 483, 484, 483, 484, 485, 486, 488, 488]
```

2026-11-18 467 → 2026-12-17 488（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `bb4346885da6` · [字段定义](../../DATASET.md)*
