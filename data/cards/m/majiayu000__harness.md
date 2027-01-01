# majiayu000/harness

⭐ 101 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/majiayu000/harness) · 个人维护 · 中文 README

**为并行 AI 编码 agent 提供编排、策略与可观测的 Rust 控制平面**

面向运行多支编码 agent 团队的开发者的 Rust 控制平面：包装 Claude Code、Codex、Anthropic API、OpenCode 等编码 agent，提供生命周期管理、策略引擎、跨 agent 评审与 OpenTelemetry 轨迹可观测。核心机制包括容器级隔离、出口网络白名单代理、四种沙箱模式（默认拒绝 root/sudo）、WORKFLOW.md 热编辑与 Web 仪表盘。单任务运行仅需 Docker 与 provider 凭据；编队模式需 Postgres 14+、API token 与 Docker Compose。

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

- 编排并行 agent 编队：任务队列、跨 agent 评审、Web 仪表盘
- 容器隔离与出口白名单代理，空 allowlist 默认拒绝全部 agent 联网
- 四种沙箱模式，默认拒绝 root/sudo 执行
- OpenTelemetry 轨迹记录执行证据

## 适用场景

- 并行运行多个编码 agent 处理 issue 与分支
- 对不受信的 issue 输入做容器级隔离
- 审计 agent 执行轨迹与完成证据

## 场景标签

`编码 Agent` `多智能体` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L23: AI development is no longer one agent in one terminal — it is fleets of agents working in parallel across issues, b
> L25: Harness is a Rust-native control plane for that fleet. It wraps AI coding agents (Claude Code, Codex, Anthropic API
> L190: Useful flags: `--project <dir>`, `--agent claude|codex|anthropic-api|opencode`,

## 星数曲线

```mermaid
xychart-beta
    title "majiayu000/harness 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-10", "2026-12-20", "2026-12-24", "2026-12-25", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 92 --> 102
    line [93, 94, 96, 97, 98, 99, 100, 101, 101]
```

2026-12-03 93 → 2027-01-01 101（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `4475045ccfb3` · [字段定义](../../DATASET.md)*
