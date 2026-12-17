# BerriAI/moyai

⭐ 370 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/BerriAI/moyai) · 组织维护

**自托管的编码 agent 编排层：在 K8s 沙箱中运行后台任务**

面向编码 agent 的自托管编排层：将 Claude Code、Codex、Hermes 及自定义 ACP harness 运行在 Kubernetes 隔离沙箱中，默认经 OpenSandbox 维护温热 Pod 池，可选 Firecracker microVM。核心机制包括 runner 侧单调 writerEpoch 防陈旧写入、run 与 webhook 幂等去重、断连后 SSE 重连回放、空闲回收前活动探测，以及每次模型调用携带用户/团队/会话/traceparent 的网关归因。默认经 Temporal 驱动 turn 执行，依赖外部 PostgreSQL，Helm chart 不捆绑这些组件，需单独供给。支持 bot 聊天、后台任务、cron 自动化与 LiteLLM Skills Hub 技能接入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ACP 协议接入 Claude Code、Codex、Hermes 等编码 agent harness
- 温热 Kubernetes Pod 池（OpenSandbox）与可选 Firecracker microVM 沙箱
- writerEpoch 单写者、幂等去重与断连 SSE 回放的执行保障
- LiteLLM Skills Hub 技能注册与 Hindsight HTTP MCP 记忆可选接入

## 适用场景

- 为团队自托管一套后台运行编码 agent 的编排平台
- 让编码任务在后台独立于浏览器会话运行并可恢复
- 将多个 agent 会话调度到 Kubernetes 沙箱并统一计费归因

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: Self-hosted orchestration layer for coding agents (Claude Code, Codex, Hermes, and custom ACP harnesses) running ins
> L16: - **Portable Kubernetes (`portable`, default)**: Warm Kubernetes Pod pool via OpenSandbox (`@alibaba-group/opensand
> L36: Moyai runs turns through Temporal by default. For local development, start a Temporal dev server in a separate term

## 星数曲线

```mermaid
xychart-beta
    title "BerriAI/moyai 星数(近 15 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-17"]
    y-axis "stars" 345 --> 372
    line [347, 349, 350, 353, 354, 353, 355, 358, 359, 360, 362, 365, 368, 369, 370]
```

2026-11-18 347 → 2026-12-17 370（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `a975535ca558` · [字段定义](../../DATASET.md)*
