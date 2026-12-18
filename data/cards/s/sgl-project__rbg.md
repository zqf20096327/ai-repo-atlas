# sgl-project/rbg

⭐ 323 · Go · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/sgl-project/rbg) · [官网](https://rolebasedgroup.github.io/) · 组织维护 · 中文 README

**在 Kubernetes 上编排多角色 LLM 推理服务的工作负载 API**

RBG 是一个 Kubernetes CRD/Operator，将 LLM 推理服务建模为基于角色的有状态组（如 gateway → router → prefill → decode），以单一单元管理部署、升级、扩缩容与故障恢复。核心机制包括 Role/RoleInstance 概念、CoordinatedPolicy 跨角色协调策略、拓扑感知调度（NVLink → PCIe → RDMA → VPC 亲和）与内置服务发现。通过 Helm 从 GitHub Releases 安装，附带 kubectl-rbg CLI（源码构建），并提供 SGLang PD 分离等推理示例，兼容 NVIDIA Dynamo、Mooncake 等生态组件。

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

- 多角色拓扑编排：Role、RoleInstance 与跨角色 CoordinatedPolicy CRD
- 硬件亲和调度：GPU-NVLink → PCIe → RDMA → VPC
- standalone 与 leader-worker 两种部署模式及 RoleTemplates 复用
- kubectl-rbg CLI 管理 RBG 资源与 LLM 部署

## 适用场景

- 在 K8s 上部署 prefill/decode 分离的 SGLang 推理服务
- 多节点张量并行推理的统一部署与滚动升级
- 按 GPU/网络拓扑调度性能敏感的推理工作负载

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L10: > 🎯 A Kubernetes API for orchestrating distributed, stateful AI inference workloads with **multi-role collaboration
> L33: |Multi-role topologies|gateway → router → prefill → decode|
> L37: **RBG** treats an inference service as a **role-based group** — a topologized, stateful, coordinated multi-role org

## 星数曲线

```mermaid
xychart-beta
    title "sgl-project/rbg 星数(近 10 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-22", "2026-11-25", "2026-11-27", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-18"]
    y-axis "stars" 314 --> 324
    line [316, 315, 316, 317, 318, 319, 320, 322, 323, 323]
```

2026-11-19 316 → 2026-12-18 323（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `84b9a69149f1` · [字段定义](../../DATASET.md)*
