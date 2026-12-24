# sgl-project/rbg

⭐ 325 · Go · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/sgl-project/rbg) · [官网](https://rolebasedgroup.github.io/) · 组织维护 · 中文 README

**面向开发者的 K8s 多角色 LLM 推理服务编排 API**

RBG 是一个 Kubernetes CRD/API，把 LLM 推理服务视为由多个角色（如 gateway、prefill、decode）组成的有状态组进行统一管理，弥补 StatefulSets/Deployments 在多角色拓扑、原子化部署升级与 GPU/网络拓扑敏感场景上的不足。提供 CoordinatedPolicy 跨角色协调策略、拓扑感知服务发现、standalone 与 leader-worker 两种部署模式、helm 安装的控制器、kubectl-rbg CLI，以及 SGLang PD 分离、NVIDIA Dynamo、Mooncake 等推理示例。需 Kubernetes 集群，各版本有 K8s 版本兼容表。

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

- 以 RoleBasedGroup CRD 将多角色推理服务作为单一单元管理
- CoordinatedPolicy 控制跨角色滚动更新与扩缩容的 maxSkew/progression
- standalonePattern 与 leaderWorkerPattern 两种部署模式
- 提供 kubectl-rbg CLI 与 SGLang/Dynamo/Mooncake 示例 YAML

## 适用场景

- 在 Kubernetes 上部署 prefill/decode 分离的 LLM 推理服务
- 对多节点张量并行推理做原子化部署、升级与故障转移
- 按 GPU NVLink/PCIe/RDMA 拓扑做硬件亲和调度
- 管理跨角色的协调滚动更新与扩缩容

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L10: > 🎯 A Kubernetes API for orchestrating distributed, stateful AI inference workloads with **multi-role collaboration
> L37: **RBG** treats an inference service as a **role-based group** — a topologized, stateful, coordinated multi-role org
> L43: |**Role**|Basic scheduling and rollout unit. Each role (prefill, decode) has its own spec, lifecycle and policies.|
> L44: |**RoleBasedGroup**|A group of roles forming one logical service (e.g., one LLM inference deployment).|

## 星数曲线

```mermaid
xychart-beta
    title "sgl-project/rbg 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-19", "2026-12-23", "2026-12-24"]
    y-axis "stars" 316 --> 326
    line [317, 318, 319, 320, 322, 323, 324, 325, 325]
```

2026-11-25 317 → 2026-12-24 325（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `9a3972703834` · [字段定义](../../DATASET.md)*
