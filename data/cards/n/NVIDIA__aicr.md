# NVIDIA/aicr

⭐ 506 · Go · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/NVIDIA/aicr) · [官网](https://docs.nvidia.com/aicr/) · 组织维护

**为平台团队生成并验证 GPU 加速 K8s AI 运行时配置**

NVIDIA 开源的 Kubernetes AI 集群运行时工具：将已验证的驱动、算子、内核与系统配置组合固化为版本锁定的 recipe，按目标环境（云、加速器、OS、工作负载意图）渲染成 Helm、Argo CD、Flux、Terraform 等部署产物，并对部署结果做多阶段验证与漂移检测。提供 aicr CLI、REST API 服务（aicrd）、Go SDK 与集群快照 Agent。自身不是 K8s 发行版或集群生命周期管理器，仅生成与验证配置。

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

- recipe 引擎：版本锁定的已知良好配置组合，渲染为多种 GitOps 部署产物
- 多阶段验证：部署、性能（训练与推理）、符合性，可分步运行
- 快照 Agent 捕获集群实时状态用于校验，aicr diff 做漂移检测
- 供应链安全：SLSA Build Level 3 溯源、SBOM 签名、Cosign 证明与离线验证

## 适用场景

- 为 GPU 加速的 Kubernetes 集群生成可复现的部署配置
- 上线前对 AI 基础设施做部署与性能验证
- 对比不同集群或不同时间的配置快照以发现漂移
- 以自维护目录发布带签名验证证据的配置配方

## 场景标签

 · 领域:AI 基础设施/云原生运维

## 证据(README 行号)

> L7: AI Cluster Runtime (AICR) is an open source project created by NVIDIA. It provides a common workflow for discovering
> L17: AICR captures known-good combinations of drivers, operators, kernels, and system configurations as version-locked *
> L48: |**`aicr` CLI**|Single binary for the full workflow: snapshot, recipe, bundle, validate, verify, diff, and trust ma

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/aicr 星数(近 19 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 480 --> 508
    line [482, 483, 485, 487, 489, 488, 489, 490, 491, 492, 493, 494, 496, 497, 498, 499, 503, 506, 506]
```

2026-11-19 482 → 2026-12-18 506（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `ab725def9128` · [字段定义](../../DATASET.md)*
