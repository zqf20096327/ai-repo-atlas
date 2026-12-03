# google/ax

⭐ 15,011 · Go · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/google/ax) · [官网](https://agentexecutor.io) · 组织维护

**为开发者编排运行大规模自主 agent 负载的声明式运行时**

AX 是 Google 开源的声明式 agent 编排运行时，面向在集群中运行大规模自主 agent 负载的场景。它以 ax.io/v1alpha1 YAML 清单声明 Task、Workspace、Model、Gateway 四类对象：在带 CPU/内存限制的沙箱中运行不受信任的 agent 代码、预接线 Git 仓库与 MCP 服务器、从 Kubernetes Secret 注入模型凭证、管理 agent 可访问的主机与凭证不可见性。底层依赖 Agent Substrate 计算运行时，CLI 采用 kubectl 风格命令，支持 suspend/resume 断点续跑、ssh 进入运行中任务，可本地运行或部署到 Kubernetes 集群。README 警告项目处于重度开发阶段，稳定版前可能出现破坏性变更。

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

- 声明式 YAML 清单定义 Task/Workspace/Model/Gateway
- 沙箱隔离运行 agent 代码并管理出网与凭证注入
- 支持 suspend/resume 暂停续跑与 ax ssh 查看 agent 状态
- 本地 ax local start 或部署到 Kubernetes/GKE 集群

## 适用场景

- 在集群中批量运行数百万个自主 agent 任务
- 隔离运行不受信任的 agent 代码并限制资源与网络
- 暂停空闲 agent 并从原状态恢复继续执行

## 场景标签

`Agent 框架` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L11: AX is a highly efficient, declarative orchestrator to run millions of autonomous agent workloads in a cluster. It r
> L37: |Configure which LLM the platform itself uses, with credentials from a Kubernetes secret|**`Model`**|
> L152: AX is aiming to grow into an agentic platform that covers session management, memory, multi-task coordination, inp

## 星数曲线

```mermaid
xychart-beta
    title "google/ax 星数(近 26 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03"]
    y-axis "stars" 13964 --> 15106
    line [14343, 14378, 14402, 14431, 14059, 14568, 14609, 14625, 14638, 14697, 14716, 14745, 14764, 14791, 14809, 14823, 14837, 14850, 14863, 14896, 14906, 14924, 14944, 14966, 14982, 15011]
```

2026-10-30 14,343 → 2026-12-03 15,011（+668）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `823d519b894a` · [字段定义](../../DATASET.md)*
