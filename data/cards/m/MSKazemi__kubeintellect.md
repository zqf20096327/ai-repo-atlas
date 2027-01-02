# MSKazemi/kubeintellect

⭐ 41 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/MSKazemi/kubeintellect) · [官网](https://kubeintellect.com) · 个人维护

**面向 Kubernetes 的人工智能 SRE：对话式诊断与审批后再执行修复**

KubeIntellect 是一个开源的 LLM 编排多智能体框架，定位为人工监督的 AI SRE：用自然语言提问后，协调器分派给 pod、指标、日志、事件等子智能体，实时查询 kubectl、Prometheus（PromQL）与 Loki（LogQL），关联证据并给出根因解释；任何变更操作（扩缩、重启、删除）须经过人工显式审批，并配有 RBAC 角色控制。仓库含 v1–v4 四代实现，v4 为当前支持版本。自托管运行，需 OpenAI 或 Azure OpenAI API key 与 Python 3.12+。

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

- 多智能体实时关联 kubectl、Prometheus、Loki 三类证据
- 破坏性操作带人工审批门与 RBAC（admin/operator/readonly）
- 四代架构并存，v4 为带功能开关的平台版本
- init 向导可部署故障 pod 场景供练习

## 适用场景

- 快速定位 pod crashloop 等事故的根因
- 以对话方式查询集群状态、重启计数与资源压力
- 在审批门控下执行扩缩、重启、删除等运维操作

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L32: KubeIntellect is an open-source, LLM-orchestrated multi-agent framework — **the human-governed AI SRE for Kubernete
> L44: - **KubeIntellect is an open-source framework for conversational, natural-language Kubernetes operations** — root-c
> L174: - **Guarded operations** — scale, restart, and delete with an explicit approval gate and RBAC, so an LLM never act

## 星数曲线

```mermaid
xychart-beta
    title "MSKazemi/kubeintellect 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-30", "2027-01-02"]
    y-axis "stars" 40 --> 43
    line [42, 41, 41]
```

2026-12-04 42 → 2027-01-02 41（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `472308422b66` · [字段定义](../../DATASET.md)*
