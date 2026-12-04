# NVIDIA/aicr

⭐ 493 · Go · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/NVIDIA/aicr) · [官网](https://docs.nvidia.com/aicr/) · 组织维护

**为平台团队生成并验证 Kubernetes 上 GPU AI 运行时配置**

NVIDIA 开源的 Kubernetes 集群运行时工具：先通过 Snapshot Agent 采集集群状态（GPU、驱动、内核、OS、operator），再按版本锁定的 recipe 生成部署工件（Helm values、Argo CD Application、Flux、Terraform 模块等），并在集群内执行部署、性能与一致性三阶段验证。以单一 aicr CLI 二进制、REST API 服务 aicrd 和 Go 库三种形态提供，支持 SLSA L3 供应链证明与离线签名验证。README 明确它不是 Kubernetes 发行版或集群生命周期管理器。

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

- 单一 CLI 覆盖 snapshot、recipe、bundle、validate、verify、diff 全流程
- 同一 recipe 可渲染为 Helm/Argo CD/Flux/Helmfile/Terraform/Rancher Fleet 工件
- 内置目录覆盖 A100/B200/GB200/H100 等 NVIDIA 加速器与多种 Kubernetes 服务
- 部署、性能（训练与推理）、一致性多阶段验证

## 适用场景

- 为 GPU Kubernetes 集群生成可复现的运行时部署配置
- 验证集群配置是否符合已发布的已验证组合
- 对比快照检测集群间或时间维度上的配置漂移

## 场景标签

 · 领域:AI 基础设施/Kubernetes 运维

## 证据(README 行号)

> L7: AI Cluster Runtime (AICR) is an open source project created by NVIDIA. It provides a common workflow for discovering
> L17: AICR captures known-good combinations of drivers, operators, kernels, and system configurations as version-locked *
> L100: At its core, AICR is a cluster configuration generator. You bring your GPU-accelerated Kubernetes cluster and your

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/aicr 星数(近 22 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 442 --> 497
    line [449, 450, 446, 464, 472, 473, 475, 477, 478, 479, 481, 482, 483, 485, 487, 489, 488, 489, 490, 491, 492, 493]
```

2026-11-01 449 → 2026-12-04 493（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `5f1b838a3b8f` · [字段定义](../../DATASET.md)*
