# google/ax

⭐ 15,449 · Go · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/google/ax) · [官网](https://agentexecutor.io) · 组织维护

**Google 的声明式 agent 编排运行时，规模化运行 agent 工作负载**

AX 是 Google 开源的 agentic 编排运行时，用类 Kubernetes 的 YAML 声明式定义 agent 任务（Task/Workspace/Model/Gateway 四类原语），在 Agent Substrate 之上以沙箱隔离执行，支持单集群数百万任务。提供 kubectl 风格 CLI（create/get/describe/resume/suspend/ssh）、本地运行与接入现有集群两种方式，支持任务暂停恢复、凭据注入、可观测性与会话管理。README 标注项目处于重度开发期，stable 前会有重大破坏性变更，采用 Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.5 天,年发版 7,22 位贡献者
- 涨星:近 1 天 **+188**(自 20261016 起算)
- 安装:github 包 `release-assets` 月下载无数据
- 平台:— · 协议:MCP

## 能力要点

- Task/Workspace/Model/Gateway 四原语声明式管理 agent 工作负载
- kubectl 风格 CLI：create/resume/suspend/ssh/get
- 沙箱隔离执行，支持任务暂停/恢复并保留 /workspace
- 本地 ax local start 或经 Agent Substrate 接入现有集群

## 适用场景

- 在集群中规模化运行大量自治 agent 任务
- 以沙箱隔离运行不可信的 agent 代码并限制资源
- 管理 agent 的网络出口策略与凭据注入
- 暂停闲置 agent 并稍后恢复工作区状态

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L11: AX is a highly efficient, declarative orchestrator to run millions of autonomous agent workloads in a cluster. It r
> L31: Agents are a new kind of workload. They are neither stateless microservices nor run-to-completion batch jobs. They 
> L150: AX is aiming to grow into an agentic platform that covers session management, memory, multi-task coordination, inp

## 星数曲线

```mermaid
xychart-beta
    title "google/ax 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 14918 --> 15497
    line [14966, 14982, 15011, 15043, 15079, 15098, 15107, 15119, 15188, 15233, 15252, 15261, 15294, 15340, 15349, 15364, 15369, 15376, 15384, 15395, 15398, 15405, 15411, 15418, 15420, 15431, 15449]
```

2026-12-01 14,966 → 2026-12-31 15,449（+483）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `e8f4b1d52ace` · [字段定义](../../DATASET.md)*
