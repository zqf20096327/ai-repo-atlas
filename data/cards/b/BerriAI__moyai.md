# BerriAI/moyai

⭐ 376 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/BerriAI/moyai) · 组织维护

**自托管编排层：在 K8s 沙箱中后台运行编码代理**

面向团队的编码代理编排层：将 Claude Code、Codex、Hermes 及自定义 ACP harness 运行在 Kubernetes 隔离沙箱中，提供后台任务执行、cron 自动化、bot 对话、会话检索 MCP 与 Hindsight 记忆接入。核心机制包括写入者 epoch 单写者保障、幂等变更去重、SSE 断线重连回放，以及每次模型调用携带用户/团队/会话归属头经 AI 网关（LiteLLM）追踪。默认经 Temporal 执行 turn，提供 portable 与 Firecracker fast-sandbox 两种运行时档位。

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

- 多 harness 支持：Claude Code、Codex、Hermes 与自定义 ACP v1
- writerEpoch 单写者与幂等去重等一致性保障
- 基于 Temporal 的后台运行与 cron 自动化调度
- skill 注册经 LiteLLM Skills Hub，含代理审批流程

## 适用场景

- 让编码代理在沙箱中后台执行任务，浏览器断开也不中断
- 团队内集中管理代理 skill 并按团队控制访问
- 对代理的每次模型调用做归属与追踪
- 跨用户与 bot 共享决策记忆（Hindsight）

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: Self-hosted orchestration layer for coding agents (Claude Code, Codex, Hermes, and custom ACP harnesses) running ins
> L27: - **AI gateway attribution**: Every model call carries user, team, session, run, harness, and W3C `traceparent` hea

## 星数曲线

```mermaid
xychart-beta
    title "BerriAI/moyai 星数(近 16 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 347 --> 378
    line [349, 350, 353, 354, 353, 355, 358, 359, 360, 362, 365, 368, 369, 370, 376, 376]
```

2026-11-20 349 → 2026-12-19 376（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c47710a06f35` · [字段定义](../../DATASET.md)*
