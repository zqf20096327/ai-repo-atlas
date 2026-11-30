# marcusquinn/aidevops

⭐ 476 · Shell · MIT · 推送 2026-11-29 · [GitHub](https://github.com/marcusquinn/aidevops) · [官网](https://www.aidevops.sh) · 个人维护

**OpenCode 的 AI DevOps 框架插件：从意图到验证交付的 Agent 自动化**

aidevops.sh 是 OpenCode 插件形式的 AI DevOps 框架，提供 17 个主 Agent、2,250+ 子 Agent、2,210+ 辅助脚本与 110+ 斜杠命令，覆盖软件交付、运维自动化、安全审计、基础设施、业务与内容生产等场景。关键机制包括按需加载上下文、模型路由分级、Pulse 定时无人值守 worker 调度、Git 安全工作流与证据留存，密钥与私有状态不进入聊天与 Git。通过 brew/npm 安装，面向开发者与团队。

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

- 17 主 Agent + 2,250+ 子 Agent + 110+ 斜杠命令的模块化编排
- Pulse 每 2 分钟调度 headless worker 实现无人值守自动交付
- provider-neutral 模型路由（simple/standard/thinking 分级）
- 密钥管理、提示注入防御与操作验证的安全门控

## 适用场景

- 用自然语言描述目标，让 Agent 全流程完成实现、验证与 PR
- 为仓库开启 Pulse worker 自动处理带 auto-dispatch 标签的 issue
- 在团队协作中统一 AI 开发约定与 Git 安全工作流

## 场景标签

`编码 Agent` `代码审查` `工作流自动化` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: **aidevops.sh** is an OpenCode
> L8: workflows, model routing, operational automation, and service integrations for
> L170: - **Routing:** provider-neutral `simple`, `standard`, and `thinking` workload tiers

## 星数曲线

```mermaid
xychart-beta
    title "marcusquinn/aidevops 星数(近 21 点)"
    x-axis ["2026-10-28", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 416 --> 481
    line [423, 425, 434, 435, 421, 441, 445, 451, 452, 454, 455, 456, 467, 468, 469, 470, 471, 473, 474, 476, 476]
```

2026-10-28 423 → 2026-11-30 476（+53）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `de944ad7e93b` · [字段定义](../../DATASET.md)*
