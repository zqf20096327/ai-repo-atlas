# Saktawdi/dsh-ha-orchestrator

⭐ 10 · JavaScript · MIT · 推送 2026-09-04 · [GitHub](https://github.com/Saktawdi/dsh-ha-orchestrator) · [官网](https://github.com/Saktawdi/dsh-ha-orchestrator) · 个人维护 · 中文 README

**给 DSH 用户提供的模型故障回退与多子智能体编排插件**

DeepSeek Harness（dsh）的 Cordis 动态插件，包含两部分能力：一是模型高可用——请求出错时按顺序切换备用模型，带冷却隔离、Provider 级熔断与恢复探测，任务中断后可重新拉起；二是 orchestrate 编排工具，支持 fanout/pipeline/supervisor/map-reduce/router 五种模式，模型可在会话中自动触发，也支持按 runId 恢复、结构化输出、多评审者与自定义子智能体（含每角色独立回退链）。安装依赖 dsh（web profile），支持 npm 一条命令、本地仓库或手动三种方式，配置界面中英双语。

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

- 模型出错自动按顺序轮换备用模型，含冷却隔离、熔断与恢复探测
- orchestrate 工具提供五种编排模式，支持 runId 恢复中断任务
- 配置页可定义自定义子智能体，支持每角色独立 fallbacks 模型链与工具白/黑名单
- 运行记录与 HA 状态持久化，斜杠命令可查看隔离、切换历史与运行详情

## 适用场景

- 长任务运行中某个模型持续报错时自动切到备用模型继续执行
- 把调研、批量审查等任务拆给多个子智能体并行完成
- 为不同子智能体角色配置各自的模型与回退链
- 编排任务中断后按 runId 从已完成子任务处继续

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L11: HA Orchestrator 是 DeepSeek Harness（dsh）的插件：
> L14: - 提供一个 `orchestrate` 工具，模型遇到适合的任务会自己调用它，把工作拆给多个子智能体并行执行（`fanout`）、分阶段执行（`pipeline`），或进行评审/归约（`supervisor`、`map-redu
> L44: `orchestrate` 工具在所有会话中可用；工具说明和系统提示词里的引导会让模型在任务可并行、分阶段或需要评审时自己调用：

## 星数曲线

```mermaid
xychart-beta
    title "Saktawdi/dsh-ha-orchestrator 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-10 10 → 2026-12-12 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `3646d39ae44e` · [字段定义](../../DATASET.md)*
