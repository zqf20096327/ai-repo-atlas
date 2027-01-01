# NVIDIA/ccluster

⭐ 18 · Go · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/NVIDIA/ccluster) · 组织维护

**给 AI 团队的 Kubernetes 原生多云 GPU 集群管理平台**

CCluster 提供单一控制平面管理分布在多云或本地的 GPU 集群：在 control-plane 集群安装 operator，注册各 infra-plane 集群后，按顺序在目标集群部署目录中的 Helm chart（GPU Operator、cert-manager、Istio、KEDA 等）及推理、训练、批处理负载，并集中汇报健康状态。按团队 namespace 隔离凭据与部署。README 声明项目处于早期，当前实现为控制平面与 chart 目录，更多能力属规划中的愿景，接口可能快速变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 控制平面统一注册并编排多个多云/本地 Kubernetes 集群
- 以 GitOps 方式按健康检查顺序部署 Helm chart 目录
- GPU 利用率机制：bin-packing、自动伸缩与负载感知调度（愿景描述）
- 提供 CLI、Go SDK（pkg/cclclient）与 Python SDK（ccluster-py）

## 适用场景

- 把分散在 AWS/GCP/Azure 等云的 GPU 集群纳入统一控制平面管理
- 在多个集群上部署并伸缩推理服务
- 按团队隔离共享一套 GPU 基础设施
- 以 GitOps 流程管理 AI 负载的部署与升级

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L8: CCluster aims to give AI teams a single control plane for their GPU fleet — provisioning clusters, deploying and sca
> L10: > **Project status: early.** What exists today is the first working slice: a control plane
> L22: - **Kubernetes-native.** Everything is expressed as Kubernetes resources and reconciled declaratively (GitOps), so 

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/ccluster 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-07", "2026-12-10", "2026-12-17", "2026-12-19", "2026-12-31", "2027-01-01"]
    y-axis "stars" 11 --> 19
    line [12, 13, 14, 15, 16, 17, 18, 18]
```

2026-12-02 12 → 2027-01-01 18（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `312c4c049be8` · [字段定义](../../DATASET.md)*
