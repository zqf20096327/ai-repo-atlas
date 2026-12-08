# google/ax

⭐ 15,107 · Go · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/google/ax) · [官网](https://agentexecutor.io) · 组织维护

**Google 开源的 agent 任务编排运行时，管理大规模 agent 工作负载**

AX 是 Google 开发的声明式 agent 编排运行时，用 YAML 清单（ax.io/v1alpha1）定义 Task、Workspace、Model、Gateway 四种原语，在集群上调度、沙箱化、暂停/恢复数百万个 agent 任务。其执行层依赖 Agent Substrate（负责 actor 调度、隔离、快照与凭证注入），CLI 采用 kubectl 风格命令（apply/get/describe/ssh），并兼容 kubectx 与 Kubernetes context。README 标注项目处于早期开发阶段，稳定版前可能出现重大破坏性变更，本地可运行也可安装到 GKE 等集群。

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

- Task/Workspace/Model/Gateway 四原语声明式管理 agent 任务
- 沙箱执行：CPU/内存限额、出口策略与凭证注入
- 任务可暂停/恢复且 /workspace 状态保留，支持 ax ssh 调试
- 发布预构建 agent 镜像（如 Antigravity）与 AX Studio 本地 Web 界面

## 适用场景

- 在集群上批量运行不受信任的 agent 代码并做资源隔离
- 统一管理 agent 任务对模型 API 与工具服务器的访问
- 暂停空闲 agent、保留工作区后续恢复继续运行
- 从本地 Kind 开发环境无缝迁移任务到远程集群

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L11: AX is a highly efficient, declarative orchestrator to run millions of autonomous agent workloads in a cluster. It r
> L31: Agents are a new kind of workload. They are neither stateless microservices nor run-to-completion batch jobs. They 
> L146: AX is aiming to grow into an agentic platform that covers session management, memory, multi-task coordination, inp

## 星数曲线

```mermaid
xychart-beta
    title "google/ax 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 13955 --> 15211
    line [14059, 14568, 14609, 14625, 14638, 14697, 14716, 14745, 14764, 14791, 14809, 14823, 14837, 14850, 14863, 14896, 14906, 14924, 14944, 14966, 14982, 15011, 15043, 15079, 15098, 15107, 15107]
```

2026-11-07 14,059 → 2026-12-08 15,107（+1,048）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `e894597cb7d5` · [字段定义](../../DATASET.md)*
