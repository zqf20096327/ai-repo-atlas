# google/ax

⭐ 15,398 · Go · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/google/ax) · [官网](https://agentexecutor.io) · 组织维护

**谷歌开源的 agent 工作负载编排运行时：声明式调度集群内自主 agent**

AX 是 Google 开源的声明式编排器，用于在集群上运行大规模自主 agent 工作负载，底层依赖 Agent Substrate 提供沙箱执行、调度与网络隔离。核心原语为 Task（隔离沙箱运行不可信 agent 代码）、Workspace（预接 Git 仓库、MCP 服务器与技能包）、Model（配置平台所用 LLM 凭据），全部以 ax.io/v1alpha1 YAML 清单表达，CLI 为 kubectl 风格，支持本地运行或部署到 GKE 等已有集群。项目处于早期开发，README 明确提示将出现破坏性变更。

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

- Task/Workspace/Model 三个原语以 YAML 清单声明 agent 任务
- 沙箱隔离运行不可信 agent 代码，支持 CPU/内存限制与凭据注入
- ax suspend/resume 支持暂停并恢复 agent 的 /workspace
- kubectl 风格 CLI，兼容 kubectx 切换集群

## 适用场景

- 在集群上批量运行 agent 工作负载并做隔离与资源限制
- 管理 agent 对外网络访问并注入凭据而不暴露给 agent
- 从本地 Kind 起步再迁移到远程 GKE 集群运行任务

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L11: AX is a highly efficient, declarative orchestrator to run millions of autonomous agent workloads in a cluster. It r
> L31: Agents are a new kind of workload. They are neither stateless microservices nor run-to-completion batch jobs. They 
> L37: |Configure which LLM the platform itself uses, with credentials from a Kubernetes secret|**`Model`**|

## 星数曲线

```mermaid
xychart-beta
    title "google/ax 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 14796 --> 15452
    line [14850, 14863, 14896, 14906, 14924, 14944, 14966, 14982, 15011, 15043, 15079, 15098, 15107, 15119, 15188, 15233, 15252, 15261, 15294, 15340, 15349, 15364, 15369, 15376, 15384, 15395, 15398]
```

2026-11-24 14,850 → 2026-12-23 15,398（+548）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `df6f137137d7` · [字段定义](../../DATASET.md)*
