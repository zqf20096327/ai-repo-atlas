# NVIDIA/aicr

⭐ 509 · Go · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/NVIDIA/aicr) · [官网](https://www.aicr.run/) · 组织维护

**为平台团队生成并验证 Kubernetes 上 GPU 加速的 AI 运行时配置**

NVIDIA 开源的 AI Cluster Runtime（AICR）：将驱动、operator、内核与系统配置的已知良好组合固化为版本锁定的 recipe，按集群快照（GPU、驱动、内核、OS）匹配后，渲染为 Helm、Argo CD、Flux、Helmfile、Terraform 或 Rancher Fleet 的部署产物，并做多阶段验证（部署、训练/推理性能、一致性）。交付形式包括 aicr 单二进制 CLI、REST API 服务 aicrd、Go SDK 与集群内快照 Agent。README 明确其不是集群发行版、供给器或托管服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- recipe 引擎将一份已验证配置渲染为 6 种部署工具的产物
- 部署、性能（训练与推理）、一致性多阶段验证
- aicr diff 对比快照检测集群配置漂移
- 供应链安全：SLSA Build Level 3 溯源、签名 SBOM、Cosign 证明与离线 bundle 验证

## 适用场景

- 为 GPU Kubernetes 集群生成可复现的部署配置产物
- 平台团队将私有验证知识沉淀为可发布的签名 recipe
- CI/CD 中通过 REST API 自动生成、查询与打包
- 气隙环境部署并离线验证 bundle 完整性

## 场景标签

 · 领域:AI 基础设施/Kubernetes 运维

## 证据(README 行号)

> L7: AI Cluster Runtime (AICR) is an open source project created by NVIDIA. It provides a common workflow for discovering
> L17: AICR captures known-good combinations of drivers, operators, kernels, and system configurations as version-locked *
> L100: At its core, AICR is a cluster configuration generator. You bring your GPU-accelerated Kubernetes cluster and your

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/aicr 星数(近 18 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-21", "2026-12-24"]
    y-axis "stars" 483 --> 510
    line [485, 487, 489, 488, 489, 490, 491, 492, 493, 494, 496, 497, 498, 499, 503, 506, 508, 508]
```

2026-11-25 485 → 2026-12-24 508（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `8d8f447eff83` · [字段定义](../../DATASET.md)*
