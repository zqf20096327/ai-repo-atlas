# MSKazemi/kubeintellect

⭐ 42 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/MSKazemi/kubeintellect) · [官网](https://kubeintellect.com) · 个人维护

**面向 Kubernetes 运维人员的对话式 AI SRE 助手**

开源的 LLM 多智能体框架，将自然语言问题分发给子代理实时查询 kubectl、Prometheus（PromQL）与 Loki（LogQL），关联证据后给出根因解释；所有变更类操作（扩缩容/重启/删除）在执行前暂停等待人工批准，并带 RBAC（admin/operator/readonly）。需 OpenAI 或 Azure OpenAI API key 及 Python 3.12+，提供 Docker 镜像、PyPI 包与 Snap 包。仓库含 v1–v4 四代架构，v4 为当前支持版本。自述为年轻项目，API 跨版本有变动。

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

- 多代理协作查询 kubectl/Prometheus/Loki 并关联证据给出根因
- 变更操作强制人工批准门 + RBAC，自治等级默认封顶 A1
- 自托管部署，Docker 镜像带 sigstore 签名证明与 SBOM
- init 向导可部署故障 pod 场景供练习

## 适用场景

- 故障响应时用自然语言排查 pod 崩溃循环的根因
- 以对话方式探索集群状态、重启计数与资源压力
- 在人工批准门控下执行扩缩容/重启/删除操作

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L32: KubeIntellect is an open-source, LLM-orchestrated multi-agent framework — **the human-governed AI SRE for Kubernete
> L44: - **KubeIntellect is an open-source framework for conversational, natural-language Kubernetes operations** — root-c
> L45: - **It is for** platform engineers, DevOps engineers, SREs, and Kubernetes operators who want to troubleshoot and m

## 星数曲线

```mermaid
xychart-beta
    title "MSKazemi/kubeintellect 星数(近 6 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-09"]
    y-axis "stars" 37 --> 43
    line [38, 39, 40, 41, 42, 42]
```

2026-11-10 38 → 2026-12-09 42（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `f5a942116143` · [字段定义](../../DATASET.md)*
