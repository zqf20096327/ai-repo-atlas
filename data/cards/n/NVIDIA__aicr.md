# NVIDIA/aicr

⭐ 506 · Go · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/NVIDIA/aicr) · [官网](https://docs.nvidia.com/aicr/) · 组织维护

**为 NVIDIA GPU Kubernetes 集群生成并验证 AI 运行时配置的工具**

NVIDIA 开源的 Kubernetes AI 基础设施工具链：将已知可用的驱动、算子、内核与系统配置组合固化为版本锁定的 recipe，再按所选部署工具（Helm、Argo CD、Flux、Helmfile、Terraform、Rancher Fleet）渲染出部署工件，并通过快照代理比对实时集群状态做部署、性能与一致性多阶段验证。提供 aicr CLI 单二进制、REST API 服务 aicrd、Go SDK，附 SLSA 证明、Cosign 签名与离线 bundle 校验。面向平台团队与集群运维者。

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

- recipe 引擎将版本锁定配置渲染为六种部署工具的工件
- 多阶段验证：部署、性能（训练/推理）与一致性
- 快照代理采集 GPU/驱动/内核/OS 状态用于验证与漂移检测
- 供应链安全：SLSA L3 证明、签名 SBOM、Cosign 证明与离线校验

## 适用场景

- 为 GPU 集群生成可复现的 Helm/Argo CD 部署配置
- 在 CI/CD 或气隙环境中通过 REST API 生成与校验 recipe
- 对比集群快照检测配置漂移
- 验证 AI 基础设施是否达到预期性能特征

## 场景标签

 · 领域:AI 基础设施/Kubernetes 运维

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `208bee961fd0` · [字段定义](../../DATASET.md)*
