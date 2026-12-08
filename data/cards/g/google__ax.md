# google/ax

⭐ 15,119 · Go · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/google/ax) · [官网](https://agentexecutor.io) · 组织维护

**Google 开源的 agent 编排运行时，声明式运行海量 agent 任务**

AX 是 Google 开源的声明式 agent 编排运行时，通过 ax.io/v1alpha1 YAML 清单声明 agent 任务、工作区与模型配置，在集群上运行大规模自主 agent 负载（宣称支持每集群数百万任务）。核心原语包括 Task（沙箱隔离与资源限制）、Workspace（预接线 Git 仓库/MCP 服务器/技能包）、Gateway（出站主机控制与凭据注入）。底层依赖 Agent Substrate 计算运行时，提供 suspend/resume/ssh 等操作，CLI 风格仿 kubectl，可运行于本地或 GKE 集群。README 标注项目处于重度开发期，后续可能有重大破坏性变更。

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

- Task/Workspace/Gateway 三原语声明式管理 agent 工作负载
- 沙箱隔离执行、凭据注入且 agent 不可见凭据
- kubectl 风格 CLI：apply/get/describe/ssh/suspend/resume
- 本地 Kind 到远程 GKE 集群任务无改动迁移

## 适用场景

- 在集群上批量运行需要隔离与状态保持的 agent 任务
- 为 agent 预配置仓库、MCP 服务器与技能包的环境
- 控制 agent 可访问的主机并安全管理模型 API 凭据

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9: **Declare an agentic task with workspaces and model specifications. AX sandboxes it, wires up its workspace, and hel
> L11: AX is a highly efficient, declarative orchestrator to run millions of autonomous agent workloads in a cluster. It r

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `3253d8716b61` · [字段定义](../../DATASET.md)*
