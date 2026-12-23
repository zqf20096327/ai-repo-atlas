# BerriAI/moyai

⭐ 378 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/BerriAI/moyai) · 组织维护

**自托管编码代理编排层：在 K8s 沙箱中运行 Claude Code 等工具**

面向团队的编码 harness 编排平台：把 Claude Code、Codex、OpenCode、Hermes 及自定义 ACP harness 运行在 Kubernetes 隔离沙箱中，通过 Temporal 驱动任务执行，支持后台运行、cron 自动化、会话检索 MCP 工具、LiteLLM Skills Hub 技能接入，以及 Microsoft Entra ID/Okta、GitHub/GitLab、Slack 集成。提供两种沙箱运行档（OpenSandbox Pod 池与 Firecracker microVM），经 Helm 部署，要求 Kubernetes 1.30+ 与 PostgreSQL。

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

- 将 Claude Code/Codex 等 ACP harness 运行于 K8s 隔离沙箱
- 后台执行与会话断线恢复（SSE 重连按 cursor 回放）
- cron 自动化经 Temporal Schedules 协调，支持并发限额
- sessions MCP 服务器提供只读会话搜索与转录读取

## 适用场景

- 团队自托管编码代理并集中管理沙箱与权限
- 把长任务交给后台会话，结果回送到聊天
- 通过 LiteLLM Skills Hub 向内部用户分发技能

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Self-hosted orchestration layer for coding harnesses (Claude Code, Codex, Hermes, OpenCode, Pi, and custom ACP harne
> L38: Moyai runs turns through Temporal by default. For local development, start a Temporal dev server in a separate term

## 星数曲线

```mermaid
xychart-beta
    title "BerriAI/moyai 星数(近 17 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 351 --> 381
    line [353, 354, 353, 355, 358, 359, 360, 362, 365, 368, 369, 370, 376, 377, 379, 378, 378]
```

2026-11-24 353 → 2026-12-23 378（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `87ba4fb66eaf` · [字段定义](../../DATASET.md)*
