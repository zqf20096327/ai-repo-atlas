# NVIDIA/aicr

⭐ 494 · Go · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/NVIDIA/aicr) · [官网](https://docs.nvidia.com/aicr/) · 组织维护

**为平台团队生成并验证 Kubernetes GPU AI 运行时配置**

NVIDIA 开源的 Kubernetes AI 集群运行时工具（AICR）：以版本锁定的 recipe 描述已知可用的驱动、算子、内核与系统配置组合，经快照 Agent 采集集群实际状态后，将 recipe 渲染为 Helm、Argo CD、Flux、Helmfile、Terraform、Rancher Fleet 等部署产物，并支持部署、性能与一致性多阶段验证。提供 aicr CLI 单二进制、aicrd REST API 服务、Go SDK 库，内置覆盖多种 NVIDIA 加速器与 Kubernetes 服务的目录，并带 SLSA 供应链证明与离线验证。平台团队与社区贡献者可自带目录、添加校验并发布签名结果。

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

- recipe 引擎按云/GPU/OS/工作负载意图匹配版本锁定配置并渲染多部署器产物
- 快照 Agent 采集 GPU、驱动、内核、OS、算子状态用于验证与漂移检测
- SLSA Level 3 溯源、签名 SBOM、Cosign 证明与离线 bundle 验证
- 提供 CLI、REST API（aicrd）与 Go SDK 三种接入方式

## 适用场景

- 为 GPU 加速的 Kubernetes 集群生成可复现的部署配置
- 在 GitOps 流水线中纳入经过验证的 AI 基础设施配置
- 对比集群快照检测配置漂移
- 在离线或 CI/CD 环境中运行配方生成与验证服务

## 场景标签

 · 领域:云原生/AI 基础设施

## 证据(README 行号)

> L7: AI Cluster Runtime (AICR) is an open source project created by NVIDIA. It provides a common workflow for discovering
> L17: AICR captures known-good combinations of drivers, operators, kernels, and system configurations as version-locked *
> L100: At its core, AICR is a cluster configuration generator. You bring your GPU-accelerated Kubernetes cluster and your

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/aicr 星数(近 20 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09"]
    y-axis "stars" 470 --> 496
    line [472, 473, 475, 477, 478, 479, 481, 482, 483, 485, 487, 489, 488, 489, 490, 491, 492, 493, 494, 494]
```

2026-11-10 472 → 2026-12-09 494（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `6ba8891139de` · [字段定义](../../DATASET.md)*
