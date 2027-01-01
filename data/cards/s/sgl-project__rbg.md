# sgl-project/rbg

⭐ 326 · Go · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/sgl-project/rbg) · [官网](https://rolebasedgroup.github.io/) · 组织维护 · 中文 README

**在 Kubernetes 上编排多角色 LLM 推理服务的 CRD 工作负载**

RBG 是一个 Kubernetes 自定义 API，将 LLM 推理服务建模为按角色（如 prefill、decode）组织的有状态工作组，作为单一单元管理部署、升级、扩缩容与故障恢复。提供跨角色的 CoordinatedPolicy 策略 CRD、拓扑感知服务发现、GPU-NVLink→PCIe→RDMA→VPC 硬件亲和调度、gang scheduling 与原地更新。附带 kubectl-rbg CLI 与 SGLang 聚合/PD 分离推理示例，并与 NVIDIA Dynamo、Mooncake 提供集成示例。要求 Kubernetes >= v1.22，通过 Helm 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将多角色推理拓扑（gateway→router→prefill→decode）作为单一有状态单元管理
- CoordinatedPolicy CRD 控制跨角色滚动更新与扩缩容的 maxSkew 与 progression
- 硬件亲和调度：GPU-NVLink→PCIe→RDMA→VPC，支持 gang scheduling
- 提供 Dynamo、Mooncake、SGLang PD 分离与聚合推理的示例配置

## 适用场景

- 在 K8s 集群部署 SGLang prefill/decode 分离式推理服务
- 多节点张量并行推理的原子化升级与扩缩容
- 需要跨角色协调滚动更新与故障恢复的推理服务运维

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L10: > 🎯 A Kubernetes API for orchestrating distributed, stateful AI inference workloads with **multi-role collaboration
> L37: **RBG** treats an inference service as a **role-based group** — a topologized, stateful, coordinated multi-role org
> L166: NVIDIA Dynamo is an open-source, datacenter-scale inference stack that orchestrates multi-node AI workloads above 

## 星数曲线

```mermaid
xychart-beta
    title "sgl-project/rbg 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-19", "2026-12-23", "2026-12-31", "2027-01-01"]
    y-axis "stars" 317 --> 327
    line [318, 319, 320, 322, 323, 324, 325, 326, 326]
```

2026-12-03 318 → 2027-01-01 326（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `a76f5c09df64` · [字段定义](../../DATASET.md)*
