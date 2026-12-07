# MSKazemi/kubeintellect

⭐ 42 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/MSKazemi/kubeintellect) · [官网](https://kubeintellect.com) · 个人维护

**Kubernetes 的对话式 AI SRE：诊断根因并审批后执行修复**

面向平台/DevOps/SRE 工程师的自然语言 Kubernetes 运维框架：协调器将问题分派给 pod、metrics、logs、events 子代理，实时查询 kubectl、Prometheus（PromQL）与 Loki（LogQL），关联证据后给出根因解释；scale/restart/delete 等变更操作在 RBAC（admin/operator/readonly）与人工审批门控下执行。读操作即时运行，需 OpenAI 或 Azure OpenAI API key 与 Python 3.12+；仓库含 v1–v4 四代实现，v4 为当前支持版本，自托管运行。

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

- 多代理协调器关联 kubectl 状态、Prometheus 指标与 Loki 日志做根因分析
- 变更操作需显式人工审批，带 RBAC 角色门控，自主级别默认封顶 A1
- 提供 kq CLI 客户端与自托管 API 服务器，容器镜像带 sigstore 证明与 SBOM
- v1–v4 四代实现共存，v4 为当前平台版，init 向导可部署故障场景供练习

## 适用场景

- 事故响应时用自然语言询问 pod 崩溃原因并拿到关联证据的根因分析
- 对话式探索集群状态、重启次数、资源压力与 PromQL/LogQL 结果
- 在审批门与 RBAC 约束下执行 scale/restart/delete 等受控变更
- 通过 init 向导部署故障 pod 场景进行诊断演练

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L32: KubeIntellect is an open-source, LLM-orchestrated multi-agent framework — **the human-governed AI SRE for Kubernete
> L44: - **KubeIntellect is an open-source framework for conversational, natural-language Kubernetes operations** — root-c
> L172: - **Incident response** — "why is this pod crashlooping?" correlates events, logs, and metrics into a root-cause a

## 星数曲线

```mermaid
xychart-beta
    title "MSKazemi/kubeintellect 星数(近 8 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-07"]
    y-axis "stars" 33 --> 43
    line [34, 36, 38, 39, 40, 41, 42, 42]
```

2026-11-07 34 → 2026-12-07 42（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `dd7a33a7242b` · [字段定义](../../DATASET.md)*
