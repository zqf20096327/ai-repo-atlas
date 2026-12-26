# majiayu000/harness

⭐ 99 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/majiayu000/harness) · 个人维护

**并行编码 agent 舰队的 Rust 治理控制平面**

面向多 agent 编码工作流的 Rust 控制平面：包装 Claude Code、Codex、Anthropic API 等编码 agent，提供生命周期管理、策略引擎、跨 agent 审查、OpenTelemetry 轨迹与 Web 仪表盘。单任务路径仅需 Docker 与 provider 凭据；舰队模式需 Postgres 14+ 与 API token。沙箱分级（read-only 至 danger-full-access）配合网络白名单代理控制 agent 出网。提供预编译二进制与源码构建两种安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Rust 控制平面统一编排 Claude Code / Codex / Anthropic API 适配器
- 策略引擎与网络白名单代理约束 agent 出网与权限（4 种沙箱模式）
- 跨 agent 审查、任务队列、OpenTelemetry 轨迹与 Web 仪表盘
- 离线 plan demo 无需模型、Docker 或数据库

## 适用场景

- 多个编码 agent 并行处理 issues 与分支时做统一编排
- 隔离不受信任的 issue 输入并在容器内运行 agent
- 对 agent 执行过程做策略管控与可观测性审计

## 场景标签

`多智能体` `编码 Agent` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L25: Harness is a Rust-native control plane for that fleet. It wraps AI coding agents (Claude Code, Codex, Anthropic API
> L197: For parallel agents, task queues, cross-agent review, and the web dashboard,

## 星数曲线

```mermaid
xychart-beta
    title "majiayu000/harness 星数(近 8 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-05", "2026-12-10", "2026-12-20", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 91 --> 100
    line [92, 93, 94, 96, 97, 98, 99, 99]
```

2026-11-27 92 → 2026-12-26 99（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `df2c2d7ec4ab` · [字段定义](../../DATASET.md)*
