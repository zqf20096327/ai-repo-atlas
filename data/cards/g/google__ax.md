# google/ax

⭐ 15,188 · Go · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/google/ax) · [官网](https://agentexecutor.io) · 组织维护

**Google 开源的 agent 编排运行时：声明式运行海量代理任务**

AX 是一个声明式 agent 编排运行时，以 ax.io/v1alpha1 YAML 清单描述 Task、Workspace、Model、Gateway 等原语，通过 kubectl 风格的 CLI（apply/get/describe/ssh/suspend/resume）在集群上调度数百万自治 agent 工作负载。依赖 Agent Substrate 提供沙箱执行、隔离、挂起/恢复快照、网络出口策略与凭据注入；Agent 本身不接触注入的凭据。支持本地运行或部署到 Kubernetes（Kind/GKE）集群。README 标注项目处于重度开发中，稳定版之前会有重大破坏性变更。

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

- Task/Workspace/Model/Gateway 四个声明式原语，YAML 清单化管理 agent 工作负载
- 沙箱隔离执行不可信 agent 代码，支持 CPU/内存限制与凭据注入
- ax suspend/resume 支持挂起空闲 agent 并保留 /workspace 恢复
- kubectl 风格 CLI，兼容 kubectx 上下文切换

## 适用场景

- 在集群上大规模运行自治 agent 任务并做隔离与资源限制
- 为 coding agent 预置 Git 仓库、MCP 服务器与技能包的工作空间
- 将 Gemini API key 等凭据保存在沙箱之外统一注入
- 从本地 Kind 集群无缝迁移任务到远程 GKE 集群

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L11: AX is a highly efficient, declarative orchestrator to run millions of autonomous agent workloads in a cluster. It r
> L37: |Configure which LLM the platform itself uses, with credentials from a Kubernetes secret|**`Model`**|
> L147: AX is aiming to grow into an agentic platform that covers session management, memory, multi-task coordination, inp

## 星数曲线

```mermaid
xychart-beta
    title "google/ax 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 14569 --> 15244
    line [14625, 14638, 14697, 14716, 14745, 14764, 14791, 14809, 14823, 14837, 14850, 14863, 14896, 14906, 14924, 14944, 14966, 14982, 15011, 15043, 15079, 15098, 15107, 15119, 15188, 15188]
```

2026-11-12 14,625 → 2026-12-11 15,188（+563）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `7ff5257564fa` · [字段定义](../../DATASET.md)*
