# SashaMIT/24-7-ai-orchestrator

⭐ 82 · Shell · MIT · 推送 2026-12-25 · [GitHub](https://github.com/SashaMIT/24-7-ai-orchestrator) · 个人维护

**用 Claude Code 全天候调度云端与本地模型的 AI 实验室蓝图**

一份搭建混合 AI 实验室的指南型仓库：由一个常驻的 Claude Code 会话担任总编排者，按心跳与告警日志唤醒，将构建、初审、复审、设计等任务作为可由云端模型或自有硬件上本地模型填充的"槽位"分配执行；合并前要求两个不同模型家族的审查与本地完整测试套件通过。提供 PDF 指南、docs 目录（概念、硬件、设置、流水线、安全、教训等）与模板脚本，从单台 Mac 起步可逐步扩展到多机实验室。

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

- 槽位化任务分配：云端与本地模型可互换填充同一角色
- 合并门槛：两家族审查 + 本地完整测试套件通过才可合并
- 15 分钟心跳与告警日志驱动的 24/7 编排循环
- 三档预算分层方案，从单 Mac 起步

## 适用场景

- 搭建全天候自动编码与审查的 AI 工作流
- 在自有硬件上逐步承接云端模型的工作负载
- 按角色组合多家云端 CLI 与本地开源模型

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: An AI coding assistant that waits for you to type is idle most of the day, and one that checks its own work lets its
> L59: Every role in the lab is a slot, not a fixed product: each one can be filled by a cloud AI or by a model on your ow

## 星数曲线

```mermaid
xychart-beta
    title "SashaMIT/24-7-ai-orchestrator 星数(近 10 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-09", "2026-12-13", "2026-12-15", "2026-12-19", "2026-12-27", "2026-12-28"]
    y-axis "stars" 45 --> 85
    line [48, 71, 75, 76, 78, 79, 80, 81, 82, 82]
```

2026-11-29 48 → 2026-12-28 82（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `2aee0b02b811` · [字段定义](../../DATASET.md)*
