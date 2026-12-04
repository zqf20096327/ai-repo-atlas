# google/ax

⭐ 15,043 · Go · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/google/ax) · [官网](https://agentexecutor.io) · 组织维护

**给开发者在集群中编排运行海量 agent 工作负载**

AX 是 Google 开源的声明式 agent 编排运行时，以类 Kubernetes 的 YAML 清单（ax.io/v1alpha1）与 kubectl 风格 CLI 管理 agent 任务：Task 提供带 CPU/内存限制的沙箱隔离执行，Workspace 预装配 Git 仓库、MCP 服务器与技能包，Model/Gateway 处理平台自身 LLM 凭据与出口网络策略。底层依赖 Agent Substrate 计算运行时完成调度、挂起/恢复与快照，支持本地 ax local 与 GKE 等集群部署，并可对运行中任务执行 ssh 与日志/指标采集。README 声明项目处于快速开发期，稳定版前可能出现重大破坏性变更。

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
- 沙箱隔离执行、凭据注入且 agent 本身不见凭据
- 挂起/恢复断点续跑，ax ssh 可检视运行中 agent
- 本地 Kind 起步，任务不变迁移至远程 GKE 集群

## 适用场景

- 在集群中以受控方式运行成千上万个自治 agent 任务
- 对不受信任的 agent 代码做资源限制与网络出口隔离
- 统一管理 agent 任务的会话、日志、指标与轨迹收集

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L11: AX is a highly efficient, declarative orchestrator to run millions of autonomous agent workloads in a cluster. It r
> L31: Agents are a new kind of workload. They are neither stateless microservices nor run-to-completion batch jobs. They 

## 星数曲线

```mermaid
xychart-beta
    title "google/ax 星数(近 26 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 13961 --> 15141
    line [14378, 14402, 14431, 14059, 14568, 14609, 14625, 14638, 14697, 14716, 14745, 14764, 14791, 14809, 14823, 14837, 14850, 14863, 14896, 14906, 14924, 14944, 14966, 14982, 15011, 15043]
```

2026-10-31 14,378 → 2026-12-04 15,043（+665）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `9844c573cf6c` · [字段定义](../../DATASET.md)*
