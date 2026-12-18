# BerriAI/moyai

⭐ 376 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/BerriAI/moyai) · 组织维护

**自托管编码 Agent 编排层：在 K8s 沙箱中调度后台任务**

面向团队的编码 Agent（Claude Code、Codex、Hermes 及自定义 ACP harness）编排层，运行在 Kubernetes 隔离沙箱内。提供后台任务执行、会话持久化与断线重连、cron 自动化、Warm Pod 池与 Firecracker microVM 两种沙箱档位，通过 LiteLLM 做模型网关归属标注，集成 Okta、GitHub、Slack。部署依赖 Temporal 与 PostgreSQL，单进程模式可关闭 Temporal 在内存中运行。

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

- 支持 Claude Code、Codex、Hermes 与自定义 ACP harness 接入
- 两种沙箱运行档位：OpenSandbox Warm Pod 池（默认）与 Firecracker microVM（可选）
- 后台执行与会话恢复：SSE 按 afterSeq 重放、工作区 checkpoint
- 每次模型调用携带用户/团队/会话/run 与 W3C traceparent 头做归属

## 适用场景

- 在企业 K8s 集群中自托管编码 Agent 的后台任务
- 团队通过 Slack/GitHub 集成与 bot 会话委派任务
- 多用户环境下按用户与团队归属模型调用与配额

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Self-hosted orchestration layer for coding agents (Claude Code, Codex, Hermes, and custom ACP harnesses) running ins
> L5: **Installing Moyai?** Deploy Moyai on Kubernetes with one script, then connect Okta, LiteLLM, GitHub, and Slack, and

## 星数曲线

```mermaid
xychart-beta
    title "BerriAI/moyai 星数(近 15 点)"
    x-axis ["2026-11-19", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-18"]
    y-axis "stars" 347 --> 378
    line [349, 350, 353, 354, 353, 355, 358, 359, 360, 362, 365, 368, 369, 370, 376]
```

2026-11-19 349 → 2026-12-18 376（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `4c8c891e316f` · [字段定义](../../DATASET.md)*
