# BerriAI/moyai

⭐ 378 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/BerriAI/moyai) · 组织维护

**自托管的编码 agent 编排层：在 K8s 沙箱中运行 Claude Code 等工具**

Commit 是一个自托管编排层，将 Claude Code、Codex、Hermes 及自定义 ACP harness 运行在 Kubernetes 上的隔离沙箱中，供团队在后台执行编码任务。机制上提供 warm Pod 池或 Firecracker microVM 两种沙箱运行档、写入者 epoch 单一写者保证、幂等变更去重、断线可续传的 SSE 执行流、空闲回收前的活动探测，以及每次模型调用携带用户/团队/会话归因头。部署依赖 PostgreSQL 与 Temporal，通过 Helm chart 或单进程开发模式运行；支持 LiteLLM Skills Hub 技能注册、bot 会话、cron 自动化与可选 Hindsight 记忆。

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

- 将 Claude Code、Codex 等编码 harness 编排进 Kubernetes 隔离沙箱
- 写入者 fencing、幂等去重、SSE 断线重放等执行保证
- LiteLLM Skills Hub 技能注册与按消息选用/自动匹配
- bot 后台任务、cron 自动化与可选 Hindsight 跨会话记忆

## 适用场景

- 让团队在共享平台上托管并运行 Claude Code/Codex 后台编码任务
- 通过 bot 会话与 cron 自动化定时执行编码工作流
- 对企业内模型调用做用户/团队/会话级归因追踪
- 需要沙箱隔离与可回收运行环境的 agent 执行平台搭建

## 场景标签

`编码 Agent` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: Self-hosted orchestration layer for coding harnesses (Claude Code, Codex, Hermes, and custom ACP harnesses) running 
> L27: - **AI gateway attribution**: Every model call carries user, team, session, run, harness, and W3C `traceparent` hea

## 星数曲线

```mermaid
xychart-beta
    title "BerriAI/moyai 星数(近 16 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 351 --> 381
    line [353, 354, 353, 355, 358, 359, 360, 362, 365, 368, 369, 370, 376, 377, 379, 378]
```

2026-11-23 353 → 2026-12-22 378（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `36a2c65373b5` · [字段定义](../../DATASET.md)*
