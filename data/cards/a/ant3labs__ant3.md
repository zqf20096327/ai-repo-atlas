# ant3labs/ant3

⭐ 15 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/ant3labs/ant3) · [官网](https://github.com/ant3labs/ant3#quick-start) · 组织维护 · 中文 README

**本地优先的 Rust 多智能体平台：agent 通过信息素协作**

以 Rust 编写的本地优先多智能体平台，单一二进制，无需外部数据库或 Node 构建。用户在任务板上发布带验收标准的任务，对等 agent 自主认领、拆分与接力，通过信息素式痕迹场（30 分钟半衰期蒸发）、能量预算、CAS 冲突裁决和独立审查者验证来协调。控制面强制容量与预算约束；可选自选模式（ANT3_SELF_SELECT=1）由 agent 自行认领任务。模型/工具循环可作独立 crate 使用。状态为 pre-1.0，定位为可信环境的本地平台。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 信息素痕迹场协调（强化/蒸发 30 分钟半衰期）
- 能量预算机制：调度预留、结算按实际用量、验收返还
- 独立审查者实例对照验收标准自动验收或打回
- 模型/工具循环可作独立 Rust crate 使用

## 适用场景

- 发布带验收标准的任务让 agent 群体自主完成
- 在同一任务与预算下对比单 agent 与 swarm 的表现
- 将模型/工具循环作为库嵌入自己的 Rust 程序

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L14: **Ant³ (Ant3) is a local-first multi-agent platform built in Rust.** Publish a task with acceptance criteria, and p
> L65: Ant³ speaks **OpenAI-compatible Chat Completions**, **OpenAI Responses**, and **Anthropic Messages**. Configuration

## 星数曲线

```mermaid
xychart-beta
    title "ant3labs/ant3 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-16", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 9 --> 16
    line [10, 11, 13, 14, 15, 15]
```

2026-12-02 10 → 2026-12-26 15（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `4e58fad9fca2` · [字段定义](../../DATASET.md)*
