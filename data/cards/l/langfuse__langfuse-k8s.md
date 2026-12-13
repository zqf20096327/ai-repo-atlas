# langfuse/langfuse-k8s

⭐ 291 · Go Template · MIT · 推送 2026-12-10 · [GitHub](https://github.com/langfuse/langfuse-k8s) · [官网](https://langfuse.com/self-hosting/deployment/kubernetes-helm) · 组织维护

**在 Kubernetes 上部署 Langfuse 的社区 Helm chart**

社区维护的仓库，提供在 Kubernetes 上部署 Langfuse 所需的资源：charts/langfuse 的 Helm chart 与 examples 目录下的示例 yaml。chart 默认捆绑部署 Postgres、ClickHouse（经 clickhouse-operator）、Valkey、SeaweedFS 等数据存储，首次安装自动生成凭证 Secret 并经 lookup 持久化；提供 v1（Bitnami）到 v2 的迁移路径、升级守卫、资源配置示例，以及 Langfuse AI 功能与 AI gateway（beta）的部署开关。要求 Helm ≥3.17、Kubernetes ≥1.28。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Helm chart 一键部署 Langfuse 及捆绑的数据存储子 chart
- 首次安装自动生成并持久化应用与数据存储凭证 Secret
- 支持 v1（Bitnami 子 chart）到 v2 的迁移与升级守卫
- 提供 AI 功能与 AI gateway（beta）的 chart 配置项

## 适用场景

- 在自有 Kubernetes 集群自托管 Langfuse
- 通过 GitOps/ArgoCD 流水线管理 Langfuse 部署
- 将 v1 Bitnami 版 chart 迁移到 v2 OSS 子 chart

## 场景标签

 · 领域:LLM 基础设施/部署运维

## 证据(README 行号)

> L7: This is a community-maintained repository that contains resources for deploying Langfuse on Kubernetes.
> L61: We provide a Helm chart that helps you deploy Langfuse on Kubernetes.
> L194: `langfuse.gateway.enabled: true` deploys the Langfuse AI gateway as its own Deployment, Service, Ingress, HPA, and

## 星数曲线

```mermaid
xychart-beta
    title "langfuse/langfuse-k8s 星数(近 7 点)"
    x-axis ["2026-11-14", "2026-11-19", "2026-11-20", "2026-12-02", "2026-12-05", "2026-12-09", "2026-12-13"]
    y-axis "stars" 284 --> 292
    line [285, 286, 288, 289, 290, 291, 291]
```

2026-11-14 285 → 2026-12-13 291（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `193cfc463a18` · [字段定义](../../DATASET.md)*
