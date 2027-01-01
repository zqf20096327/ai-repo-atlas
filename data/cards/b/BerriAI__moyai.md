# BerriAI/moyai

⭐ 386 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/BerriAI/moyai) · 组织维护

**自托管后台编码 agent 编排平台：沙箱运行会话**

在自有 Kubernetes 集群的隔离沙箱中运行 Claude Code、Codex、OpenCode 等编码 harness，也可在本机单命令运行；支持从 Web 应用、Slack、Teams、webhook 发起工作，会话经 Temporal 持久化执行，关闭页面或 pod 失联后可恢复，并提供工作区 checkpoint、每调用归属追踪（user/team/trace）、SSO 登录与沙箱桌面接管（Computer）功能。本地运行需 Node.js 22+ 与模型 key；Kubernetes 部署脚本捆绑 Temporal、OpenSandbox 与 PostgreSQL。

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

- 多 harness 支持并可在会话中用 !harness/!model 切换
- 经 Temporal 的后台执行与断连恢复（SSE 重连、事件回放）
- 每次模型调用携带 user/team/session/trace 归属头
- 本地单命令运行，无 Docker/K8s/数据库依赖

## 适用场景

- 让编码 agent 在后台长时执行修复任务，断连不丢会话
- 在 Slack/Teams 中提及即启动 agent 会话
- 在自建 K8s 集群中以沙箱隔离方式运行 agent

## 场景标签

 · 领域:开发者工具/Agent 基础设施

## 证据(README 行号)

> L5: Moyai runs coding harnesses (**Claude Code, Codex, Hermes, OpenCode, Pi, GitHub Copilot, and custom ACP harnesses**)
> L47: - **Models.** Your keys stay in the launcher. Harnesses get a per-run token for a loopback relay that forwards to A

## 星数曲线

```mermaid
xychart-beta
    title "BerriAI/moyai 星数(近 17 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 356 --> 388
    line [358, 359, 360, 362, 365, 368, 369, 370, 376, 377, 379, 378, 379, 381, 382, 386, 386]
```

2026-12-02 358 → 2027-01-01 386（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `21fd691b3c5a` · [字段定义](../../DATASET.md)*
