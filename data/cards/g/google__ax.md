# google/ax

⭐ 15,364 · Go · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/google/ax) · [官网](https://agentexecutor.io) · 组织维护

**Google 开源的 agent 编排运行时：集群中声明式运行海量 agent 任务**

AX 是一个声明式的 agentic 编排运行时，以 ax.io/v1alpha1 YAML 清单定义 Task、Workspace、Model、Gateway 四类原语，在 Agent Substrate 计算层之上对 agent 工作负载做沙箱隔离、凭证注入、网络出站策略与暂停/恢复调度，目标规模为单集群数百万任务。提供 kubectl 风格的 CLI（create/get/describe/ssh/suspend/resume）、本地运行模式与 Kind→GKE 集群迁移路径，另有 AX Studio 本地 Web 应用。README 标明项目处于活跃开发期，稳定版前可能出现重大破坏性变更。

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

- Task/Workspace/Model/Gateway 四个声明式原语覆盖沙箱、预热、模型配置与出站管控
- kubectl 风格 CLI，支持 ssh 进入运行中的 agent 查看状态
- 任务可挂起并以 /workspace 完整状态恢复
- 镜像按 digest 固定，提供 Antigravity 等预构建 agent 镜像

## 适用场景

- 在集群中大规模运行不可信的 agent 代码并做资源隔离
- 把模型 API key 保存在沙箱外、通过 Gateway 注入凭证
- 暂停闲置 agent、稍后带着工作区恢复
- 从本地 Kind 环境无缝迁移任务到 GKE 集群

## 场景标签

`Agent 框架` `工作流自动化` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L11: AX is a highly efficient, declarative orchestrator to run millions of autonomous agent workloads in a cluster. It r
> L31: Agents are a new kind of workload. They are neither stateless microservices nor run-to-completion batch jobs. They 
> L147: AX is aiming to grow into an agentic platform that covers session management, memory, multi-task coordination, inp

## 星数曲线

```mermaid
xychart-beta
    title "google/ax 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 14706 --> 15407
    line [14764, 14791, 14809, 14823, 14837, 14850, 14863, 14896, 14906, 14924, 14944, 14966, 14982, 15011, 15043, 15079, 15098, 15107, 15119, 15188, 15233, 15252, 15261, 15294, 15340, 15349]
```

2026-11-18 14,764 → 2026-12-17 15,349（+585）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `13c36ea19a32` · [字段定义](../../DATASET.md)*
