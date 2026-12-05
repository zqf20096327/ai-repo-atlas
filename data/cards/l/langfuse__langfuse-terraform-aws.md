# langfuse/langfuse-terraform-aws

⭐ 67 · HCL · MIT · 推送 2026-12-03 · [GitHub](https://github.com/langfuse/langfuse-terraform-aws) · 组织维护

**在 AWS 上以 Terraform 部署 Langfuse 可观测平台的模块**

面向在 AWS 上自托管 Langfuse 团队的 Terraform 模块：通过 EKS/Fargate、RDS、ClickHouse、EFS 等 AWS 托管服务部署 LLM 可观测平台 Langfuse，提供 Route53 DNS、复用已有 VPC、容器资源配置、代码评估 Lambda 隔离执行环境与 Agent 沙箱（MicroVM）等可选项。README 给出模块引用、terraform init/apply 部署步骤，以及首次安装的两类调度竞态问题的处理命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个 Terraform 模块完成 Langfuse 全栈 AWS 部署（EKS/Fargate、Route53 DNS、ClickHouse 等）
- 支持接入已有 VPC 并自动打上 Load Balancer Controller 所需子网标签
- 可选启用代码评估执行器与 Agent 沙箱 Lambda MicroVM（隔离 VPC、deny-all 安全组）
- 内置容器资源配置默认值（web/worker 2 CPU、4 GiB 等）

## 适用场景

- 在 AWS 上自托管生产级 Langfuse 可观测平台
- 把 Langfuse 部署进企业已有 VPC
- 为 Langfuse 的代码评估与 Agent 沙箱配置隔离执行环境

## 场景标签

 · 领域:云基础设施/LLM 可观测性部署

## 证据(README 行号)

> L5: This repository contains a Terraform module for deploying Langfuse - the open-source LLM observability platform - on
> L6: This module aims to provide a production-ready, secure, and scalable deployment using managed services whenever poss

## 星数曲线

```mermaid
xychart-beta
    title "langfuse/langfuse-terraform-aws 星数(近 5 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-26", "2026-12-04", "2026-12-05"]
    y-axis "stars" 63 --> 68
    line [64, 65, 66, 67, 67]
```

2026-11-02 64 → 2026-12-05 67（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `1e0025f11ba9` · [字段定义](../../DATASET.md)*
