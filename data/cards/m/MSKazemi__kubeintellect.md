# MSKazemi/kubeintellect

⭐ 42 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/MSKazemi/kubeintellect) · [官网](https://kubeintellect.com) · 个人维护

**面向 Kubernetes 运维人员的自然语言 AI SRE 排障助手**

一个以 LLM 编排多 agent 的 Kubernetes 运维框架：用自然语言提问后，系统分发到 pod、metrics、logs、events 等子 agent，实时查询 kubectl、Prometheus（PromQL）与 Loki（LogQL），关联证据给出根因解释；scale/restart/delete 等变更操作须人工审批并通过 RBAC（admin/operator/readonly）门控。需 OpenAI 或 Azure OpenAI API key 与 Python 3.12+，支持 Docker、PyPI、Snap 安装；v4 为当前版本，v1–v3 为历史架构。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多 agent 协调器实时关联 kubectl 状态、Prometheus 指标与 Loki 日志
- 所有变更操作（scale/restart/delete）暂停等待人工审批，带 RBAC 门控
- 提供 kq CLI 客户端与 API server，可自托管
- init 向导可部署故障 pod 场景供练习 RCA

## 适用场景

- 事故响应：关联事件、日志与指标给出根因解释
- 对话式探索集群状态、重启计数与 PromQL/LogQL 结果
- 在审批门控下执行 scale/restart/delete 等运维操作
- 部署故障场景练习排障诊断

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L32: KubeIntellect is an open-source, LLM-orchestrated multi-agent framework — **the human-governed AI SRE for Kubernete
> L45: - **It is for** platform engineers, DevOps engineers, SREs, and Kubernetes operators who want to troubleshoot and m
> L172: - **Incident response** — "why is this pod crashlooping?" correlates events, logs, and metrics into a root-cause a

## 星数曲线

```mermaid
xychart-beta
    title "MSKazemi/kubeintellect 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-25"]
    y-axis "stars" 38 --> 43
    line [39, 40, 41, 42, 42]
```

2026-11-26 39 → 2026-12-25 42（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `cc70a7982e41` · [字段定义](../../DATASET.md)*
