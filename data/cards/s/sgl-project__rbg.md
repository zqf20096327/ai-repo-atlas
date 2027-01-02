# sgl-project/rbg

⭐ 326 · Go · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/sgl-project/rbg) · [官网](https://rolebasedgroup.github.io/) · 组织维护 · 中文 README

**在 Kubernetes 上编排多角色 LLM 推理服务的 CRD 工作负载**

RBG 是一个 Kubernetes 自定义 API，将 LLM 推理服务视为一个基于角色的组来编排：每个角色（如 prefill、decode）有独立的 spec、生命周期与策略，跨角色的部署、升级、扩缩容与故障恢复以原子方式协调。提供 RoleInstance 原地更新、CoordinatedPolicy 跨角色策略、拓扑感知服务发现与 GPU-NVLink→PCIe→RDMA 硬件亲和调度。通过 Helm 安装控制器，附带 kubectl-rbg CLI 与 SGLang 聚合/PD 分离、NVIDIA Dynamo、Mooncake 等示例。面向在 K8s 上运维 LLM 推理服务的工程师，要求集群满足版本兼容表。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将 gateway→router→prefill→decode 多角色拓扑作为单一单元管理
- CoordinatedPolicy 控制滚动更新与扩缩容的 maxSkew 和 progression
- 硬件亲和调度：GPU-NVLink → PCIe → RDMA → VPC
- 提供 kubectl-rbg CLI 管理资源与 LLM 部署

## 适用场景

- 在 Kubernetes 上部署 SGLang PD 分离式推理服务
- 多节点张量并行推理的 leader-worker 部署
- 跨角色的协调滚动升级与联动故障恢复

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L10: > 🎯 A Kubernetes API for orchestrating distributed, stateful AI inference workloads with **multi-role collaboration
> L29: Traditional Kubernetes primitives (StatefulSets / Deployments) struggle with LLM inference services that:
> L168: NVIDIA Dynamo is an open-source, datacenter-scale inference stack that orchestrates multi-node AI workloads above 

## 星数曲线

```mermaid
xychart-beta
    title "sgl-project/rbg 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-19", "2026-12-23", "2026-12-31", "2027-01-02"]
    y-axis "stars" 317 --> 327
    line [318, 319, 320, 322, 323, 324, 325, 326, 326]
```

2026-12-04 318 → 2027-01-02 326（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `1f8600d24a90` · [字段定义](../../DATASET.md)*
