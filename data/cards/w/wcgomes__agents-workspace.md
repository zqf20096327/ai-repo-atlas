# wcgomes/agents-workspace

⭐ 11 · Shell · 推送 2026-12-21 · [GitHub](https://github.com/wcgomes/agents-workspace) · 个人维护

**为编码 agent 工具分发技能与工作流策略的轻量安装器**

面向 Claude Code、Codex、Copilot、OpenCode 等编码 agent 工具的一套工作流配置：通过 shell 安装脚本把技能文件、三个子代理角色（builder/reviewer/researcher）与共享指令写入目标工具的全局配置。设计上主代理自行执行大部分工作，仅在宽泛调研、大型独立部分与独立评审时委派子代理，并按任务分层路由模型。不提供运行时，模型、工具与子代理由宿主工具供给；安装依赖 Bash、curl、unzip。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- curl 安装脚本将技能与 agent 配置写入各工具全局目录
- builder/reviewer/researcher 三个子代理角色配置
- 按 light/scoped/standard 三档对子代理做模型与 effort 路由
- 支持 --antigravity/--claude/--codex/--copilot/--grok/--opencode 选择目标工具

## 适用场景

- 给多个编码 agent 工具统一安装同一套工作流技能
- 为大型或风险较高的任务引入独立评审子代理
- 按任务成本控制子代理所用模型档位

## 场景标签

`编码 Agent` `多智能体` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L5: **A lightweight agentic workflow for Claude Code, Codex, OpenCode, and more.**
> L25: It works for anything with a result you can check, from a code change to a market report or a launch plan. It distr
> L128: |`--antigravity`, `--claude`, `--codex`, `--copilot`, `--grok`, `--opencode`|Select target tools.|

## 星数曲线

```mermaid
xychart-beta
    title "wcgomes/agents-workspace 星数(近 3 点)"
    x-axis ["2026-10-24", "2026-12-21", "2026-12-23"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-10-24 10 → 2026-12-23 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `25041e23813a` · [字段定义](../../DATASET.md)*
