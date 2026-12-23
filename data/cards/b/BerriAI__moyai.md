# BerriAI/moyai

⭐ 378 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/BerriAI/moyai) · 组织维护

**自托管编码 agent 编排层：在 K8s 沙箱中运行 Claude Code 等工具**

面向团队的编码 harness（Claude Code、Codex、Hermes、OpenCode 及自定义 ACP harness）编排层，在 Kubernetes 隔离沙箱中运行。提供暖 Pod 池与 Firecracker microVM 两种沙箱运行档位，后台执行任务（浏览器断开后仍继续）、SSE 断线重连回放、检查点持久化、空闲沙箱回收，并通过 Temporal 支持定时自动化与 bot 聊天；每次模型调用携带用户/团队/会话归属头。部署需 Kubernetes 1.30+、PostgreSQL，默认依赖 Temporal，接入 LiteLLM、GitHub、Slack、Okta。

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

- 在 Kubernetes 隔离沙箱中运行 Claude Code/Codex/OpenCode 等 ACP harness
- 断线韧性执行与 SSE 回放、沙箱检查点与空闲回收探测
- 模型调用带 user/team/session/traceparent 归属头的网关审计
- Temporal 定时自动化、bot 聊天与后台任务委派（delegate_task）

## 适用场景

- 企业内自托管编码 agent 的统一编排与沙箱隔离运行
- 为每次模型调用记录用户与团队归属以便审计
- 后台运行编码任务，浏览器关闭后任务继续执行
- 通过定时自动化向团队聊天交付任务结果

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Self-hosted orchestration layer for coding harnesses (Claude Code, Codex, Hermes, OpenCode, and custom ACP harnesses
> L27: - **AI gateway attribution**: Every model call carries user, team, session, run, harness, and W3C `traceparent` hea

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `263aee961f2e` · [字段定义](../../DATASET.md)*
