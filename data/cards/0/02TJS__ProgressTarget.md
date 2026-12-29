# 02TJS/ProgressTarget

⭐ 15 · JavaScript · MIT · 推送 2026-11-12 · [GitHub](https://github.com/02TJS/ProgressTarget) · 个人维护 · 中文 README

**为 DSH/Codex 智能体提供持久化计划、质量门与进度视图的插件**

为 AI agent 任务提供持久化执行计划、可量化质量门与可见进度：每个会话拥有独立计划，先规划、显式授权后再执行。包含两个独立安装的插件——DSH 版（DSH Web 内进度标签页）与 Codex 版（本地浏览器仪表盘）。两者均支持质量指标、必需交付物、依赖感知的阶段划分、北京时间截止期限、资源快照、重试与受保护历史。不提供实验执行器或后台调度器。MIT 许可。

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

- 每会话独立计划，先规划后显式授权执行
- 质量门、必需交付物与依赖感知的阶段划分
- 资源快照、重试与受保护历史
- DSH 与 Codex 两个独立安装的插件版本

## 适用场景

- 为 agent 长任务建立带阶段与截止期限的执行计划
- 在 DSH Web 中跟踪任务的执行进度
- 在 Codex 会话中通过本地仪表盘查看计划状态

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: Persistent plans, measurable quality gates, and visible progress for AI agent tasks. Each conversation owns its plan
> L11: |DeepSeek Harness (DSH)|2.1.0|Progress tab in DSH Web|DSH plugin|
> L70: Codex uses a local read-only webpage. Its optional SessionStart, Stop, and Interrupt hooks require host trust; inst

## 星数曲线

```mermaid
xychart-beta
    title "02TJS/ProgressTarget 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-11-30 15 → 2026-12-29 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `2da72001be71` · [字段定义](../../DATASET.md)*
