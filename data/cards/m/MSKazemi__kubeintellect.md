# MSKazemi/kubeintellect

⭐ 42 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/MSKazemi/kubeintellect) · [官网](https://kubeintellect.com) · 个人维护

**面向 Kubernetes 运维的 AI SRE：自然语言诊断与审批后修复**

LLM 编排的多 agent 框架，用自然语言对 Kubernetes 集群做根因分析与操作：协调器将问题分发给 pod、metrics、logs、events 子 agent，实时查询 kubectl、Prometheus（PromQL）、Loki（LogQL）并关联证据回答。所有变更操作（scale/restart/delete）暂停等待人工审批，配 RBAC（admin/operator/readonly），自动变更默认 A1 需显式 allowlist。需 OpenAI 或 Azure OpenAI API key 与 Python 3.12+；仓库含 v1–v4 四代实现，v4 为当前支持线。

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

- 多 agent 关联 kubectl 状态、Prometheus 指标与 Loki 日志输出根因
- 破坏性操作强制人工审批门 + RBAC 三级角色
- Docker 镜像带 sigstore 签名证明与 SBOM，PyPI 与 Snap 可安装
- 仓库保留 v1–v4 四代架构谱系，各代独立 README 与文档

## 适用场景

- 故障响应时用自然语言问 pod 崩溃原因并拿到关联证据
- 以对话方式巡检集群状态、重启计数与 PromQL/LogQL 结果
- 在审批门控制下执行扩缩容、重启、删除等集群操作
- 用 init 向导部署故障场景练习 RCA

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L32: KubeIntellect is an open-source, LLM-orchestrated multi-agent framework — **the human-governed AI SRE for Kubernete
> L45: - **It is for** platform engineers, DevOps engineers, SREs, and Kubernetes operators who want to troubleshoot and m
> L48: - **It is different from read-only AI diagnostics tools** because it can also *act* — scale, restart, delete — but 

## 星数曲线

```mermaid
xychart-beta
    title "MSKazemi/kubeintellect 星数(近 7 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-08"]
    y-axis "stars" 35 --> 43
    line [36, 38, 39, 40, 41, 42, 42]
```

2026-11-08 36 → 2026-12-08 42（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `716ca74e45ae` · [字段定义](../../DATASET.md)*
