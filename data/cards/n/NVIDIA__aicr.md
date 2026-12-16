# NVIDIA/aicr

⭐ 506 · Go · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/NVIDIA/aicr) · [官网](https://docs.nvidia.com/aicr/) · 组织维护

**面向平台团队：生成并验证 Kubernetes GPU 集群 AI 运行时配置**

NVIDIA 开源的 AI Cluster Runtime（AICR），以 recipe 形式固化经过验证的驱动、算子、内核与系统配置组合，并渲染为 Helm、Argo CD、Flux、Helmfile、Terraform、Rancher Fleet 等部署工具的工件。工作流包含集群能力快照、recipe 匹配、部署产物生成与多阶段验证（部署/性能/一致性）。提供单二进制 CLI、REST API 服务器（aicrd）、Go SDK 与快照 Agent；含 SLSA L3 溯源与 Cosign 签名验证。README 声明其不是 Kubernetes 发行版或集群生命周期管理系统。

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

- 将已知可用配置固化为版本锁定的 recipe，渲染为多种部署工具工件
- 多阶段验证：部署、性能（训练/推理）与一致性检查
- 提供 CLI、REST API（aicrd）、Go SDK 与集群快照 Agent
- 供应链安全：SLSA Build Level 3 溯源、签名 SBOM、Cosign/Sigstore 证明

## 适用场景

- 为 GPU 加速的 Kubernetes 集群生成可复现的部署配置
- 在 CI/CD 中校验集群配置是否符合已验证 recipe
- 对比两个快照以发现集群配置漂移
- 气隙环境中通过 API 服务器生成部署工件

## 场景标签

`代码生成` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L7: AI Cluster Runtime (AICR) is an open source project created by NVIDIA. It provides a common workflow for discovering
> L17: AICR captures known-good combinations of drivers, operators, kernels, and system configurations as version-locked *
> L48: |**`aicr` CLI**|Single binary for the full workflow: snapshot, recipe, bundle, validate, verify, diff, and trust ma

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/aicr 星数(近 19 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 477 --> 505
    line [479, 481, 482, 483, 485, 487, 489, 488, 489, 490, 491, 492, 493, 494, 496, 497, 498, 499, 503]
```

2026-11-17 479 → 2026-12-16 503（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `176ece82fbd4` · [字段定义](../../DATASET.md)*
