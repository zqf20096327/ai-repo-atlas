# BerriAI/moyai

⭐ 386 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/BerriAI/moyai) · 组织维护

**自托管后台编码 Agent 运行平台：在自有集群中运行编码工具会话**

在隔离沙箱（本地或自有 Kubernetes 集群）中运行 Claude Code、Codex、OpenCode、GitHub Copilot 等 ACP 编码 harness 的自托管平台。会话可从 Web、Slack、Teams、webhook 或定时自动化发起，由 Temporal 驱动后台执行，支持断线重连与工作区检查点恢复。模型调用经 loopback relay 或已有 LiteLLM 网关完成，并携带用户/团队/会话/trace 归因。本地模式无需 Docker、数据库与登录；本地模式不含团队、SSO、Slack/Teams 集成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 harness 支持，可在线程中途用 !harness/!model 切换 harness 或模型
- 每会话独立沙箱，含 shell、git 与工作区检查点，Temporal 驱动可恢复执行
- 每次模型调用携带用户、团队、会话、run 与 W3C traceparent 归因头
- Computer 功能可实时查看沙箱桌面、接管控制并交还给 harness

## 适用场景

- 团队在 Slack/Teams 中发起后台编码任务并由平台追踪
- 在自有 Kubernetes 集群中为编码 agent 提供隔离且可恢复的执行环境
- 通过 webhook 或定时自动化触发编码会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: ### Self-hosted coding agents for background work.
> L5: Moyai runs coding harnesses (**Claude Code, Codex, Hermes, OpenCode, Pi, GitHub Copilot, and custom ACP harnesses**)
> L47: - **Models.** Your keys stay in the launcher. Harnesses get a per-run token for a loopback relay that forwards to A

## 星数曲线

```mermaid
xychart-beta
    title "BerriAI/moyai 星数(近 17 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-31"]
    y-axis "stars" 352 --> 389
    line [355, 358, 359, 360, 362, 365, 368, 369, 370, 376, 377, 379, 378, 379, 381, 382, 386]
```

2026-12-01 355 → 2026-12-31 386（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `402b934f1a32` · [字段定义](../../DATASET.md)*
