# NVIDIA/aicr

⭐ 506 · Go · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/NVIDIA/aicr) · [官网](https://docs.nvidia.com/aicr/) · 组织维护

**NVIDIA 的 Kubernetes GPU 集群 AI 运行时配置生成与验证工具**

NVIDIA 开源的 AI Cluster Runtime：为 Kubernetes 上的 GPU 加速集群提供发现集群能力、匹配配方、生成部署产物与验证基础设施的统一工作流。核心机制是把经验证的驱动、算子、内核、系统配置组合固化为版本锁定的 recipe，并渲染为 Helm、Argo CD、Flux、Terraform 等既有部署工具的产物；支持多阶段验证（部署、性能、一致性）、快照对比的漂移检测，以及基于 SLSA/Cosign 的目录签名与证据验证。提供 CLI 单二进制、REST API 服务端（aicrd）、Go SDK 与集群内快照 Agent。定位为集群配置生成器，本身不是发行版或供应器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将已知可用配置固化为版本锁定 recipe 并渲染为 Helm/Argo CD/Flux/Terraform/Fleet 等产物
- 多阶段验证：部署、性能（训练与推理）与一致性检查
- SLSA Build Level 3 溯源、签名 SBOM 与 Cosign 离线验证
- CLI 单二进制 + REST API 服务端 + Go SDK 三种接入形态

## 适用场景

- 为不同云/OS/GPU 组合批量生成可复现的 K8s GPU 集群部署配置
- 对已有集群做快照比对，检测配置漂移
- 平台团队发布并签名自己环境下的验证证据

## 场景标签

 · 领域:云基础设施/MLOps 基础设施

## 证据(README 行号)

> L7: AI Cluster Runtime (AICR) is an open source project created by NVIDIA. It provides a common workflow for discovering
> L17: AICR captures known-good combinations of drivers, operators, kernels, and system configurations as version-locked *
> L100: At its core, AICR is a cluster configuration generator. You bring your GPU-accelerated Kubernetes cluster and your

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/aicr 星数(近 19 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19"]
    y-axis "stars" 480 --> 508
    line [482, 483, 485, 487, 489, 488, 489, 490, 491, 492, 493, 494, 496, 497, 498, 499, 503, 506, 506]
```

2026-11-20 482 → 2026-12-19 506（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `f1e686983e97` · [字段定义](../../DATASET.md)*
