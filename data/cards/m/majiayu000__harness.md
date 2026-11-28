# majiayu000/harness

⭐ 92 · Rust · MIT · 推送 2026-11-19 · [GitHub](https://github.com/majiayu000/harness) · 个人维护

**Rust 控制平面：治理并行运行的编码 Agent 舰队**

用 Rust 编写的控制平面，为 Claude Code、Codex、Anthropic API 等编码 Agent 提供结构化生命周期管理、策略执行与审查反馈循环。单任务模式经 Docker 容器与出口代理运行一个 Agent，无需服务器；舰队模式提供任务队列、跨 Agent 审查与 Web 仪表盘，需 Postgres 14+ 与 API 令牌。安装提供四平台预编译二进制，也可 cargo 从源码构建（Rust 1.88+，嵌入仪表盘需 Bun）。默认拒绝 root/sudo 环境，网络按 allowlist 收紧。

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

- 统一任务/线程/回合生命周期编排多个并行 Agent，适配器接入 Claude Code CLI、Codex CLI 与 Anthropic API
- 策略引擎与出口 allowlist 代理控制 Agent 网络访问，支持四种沙箱模式
- 跨 Agent 审查与 OpenTelemetry 执行轨迹观测
- Console v3 Web 仪表盘提供九个视图展示提交、审批、事件与用量

## 适用场景

- 在受策略管控的容器沙箱中运行单个编码 Agent 任务
- 管理跨仓库/分支并行工作的 Agent 舰队并集中审批
- 通过 OpenTelemetry 轨迹审计 Agent 的执行证据

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L25: Harness is a Rust-native control plane for that fleet. It wraps AI coding agents (Claude Code, Codex, Anthropic API
> L234: - **Fleet orchestration** — Run many agents in parallel with a unified task/thread/turn lifecycle; pluggable adapt

## 星数曲线

```mermaid
xychart-beta
    title "majiayu000/harness 星数(近 9 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-10-30", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-28"]
    y-axis "stars" 84 --> 93
    line [85, 86, 87, 88, 85, 89, 91, 92, 92]
```

2026-10-26 85 → 2026-11-28 92（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `588331900257` · [字段定义](../../DATASET.md)*
