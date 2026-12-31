# MSKazemi/kubeintellect

⭐ 41 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/MSKazemi/kubeintellect) · [官网](https://kubeintellect.com) · 个人维护

**Kubernetes 集群的对话式 AI SRE：诊断根因并审批后执行修复**

一个 LLM 编排的多 agent 框架，定位为人工监管的 Kubernetes AI SRE。以自然语言提问后，协调器分派 pod/指标/日志/事件子 agent，实时查询 kubectl、Prometheus（PromQL）与 Loki（LogQL），关联证据给出根因解释；扩缩容、重启、删除等变更操作须人工显式批准，并受 RBAC（admin/operator/readonly）约束。需 OpenAI 或 Azure OpenAI API key 与 Python 3.12+。仓库含 v1–v4 四代架构，v4 为当前支持版本；提供 PyPI 包、Docker 镜像与 Snap 包。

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

- 协调器分派 pod/指标/日志/事件子 agent，实时关联 kubectl、PromQL、LogQL 证据
- 所有变更操作须人工显式批准，配 RBAC 角色（admin/operator/readonly）
- v1–v4 四代自包含架构并存，v4 为当前支持版本
- 提供 kq 客户端、Docker/Compose 镜像、Snap 包与 Kind 本地试运行向导

## 适用场景

- 事故响应时用自然语言询问 pod 崩溃根因，获取事件/日志/指标关联分析
- 以对话方式探索集群状态、重启次数与 PromQL/LogQL 结果
- 在审批门控与 RBAC 下执行扩缩容、重启、删除等变更操作
- 用 init 向导部署故障 pod 场景做诊断练习

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L32: KubeIntellect is an open-source, LLM-orchestrated multi-agent framework — **the human-governed AI SRE for Kubernete
> L44: - **KubeIntellect is an open-source framework for conversational, natural-language Kubernetes operations** — root-c
> L46: - **It helps you diagnose incidents faster** by correlating kubectl state, Prometheus metrics, and Loki logs throug

## 星数曲线

```mermaid
xychart-beta
    title "MSKazemi/kubeintellect 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-30", "2026-12-31"]
    y-axis "stars" 39 --> 43
    line [40, 41, 42, 41, 41]
```

2026-12-02 40 → 2026-12-31 41（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `99288899019c` · [字段定义](../../DATASET.md)*
