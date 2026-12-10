# langfuse/langfuse-terraform-gcp

⭐ 34 · HCL · MIT · 推送 2026-12-07 · [GitHub](https://github.com/langfuse/langfuse-terraform-gcp) · 组织维护

**在 GCP 上一键部署 Langfuse 可观测平台的 Terraform 模块**

面向需要在 Google Cloud 上自托管 Langfuse 的团队，提供声明式 Terraform 模块：创建 VPC、GKE 集群、Cloud SQL PostgreSQL、Memorystore Redis、Cloud Storage、由官方 operator 管理的 ClickHouse 集群，以及 TLS 证书、Cloud DNS、IAM 与防火墙等完整栈。要求两阶段 apply（先建集群再全量部署），支持接入外部 ClickHouse、注入自定义环境变量，并可开关部署 Langfuse AI Gateway。模块版本 1.0.17 起基于 Helm chart v2，部署 Langfuse v4，不提供旧版自动迁移。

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

- 一条 terraform apply 创建完整 Langfuse 栈（VPC/GKE/SQL/Redis/存储/ClickHouse）
- 支持外部 ClickHouse（如 ClickHouse Cloud）替换内置集群
- 可选部署 Langfuse AI Gateway（独立 Ingress，620s 后端超时）
- 通过 app_version 变量固定或升级 Langfuse 应用版本

## 适用场景

- 在自有 GCP 账号上生产化自托管 Langfuse 可观测平台
- 使用已有 ClickHouse Cloud 实例作为后端数据仓库
- 需要 AI Gateway 与 Langfuse 一同部署的场景

## 场景标签

 · 领域:LLM 基础设施/部署运维

## 证据(README 行号)

> L5: This repository contains a Terraform module for deploying Langfuse - the open-source LLM observability platform - on
> L79: This module creates a complete Langfuse stack with the following components:

## 星数曲线

```mermaid
xychart-beta
    title "langfuse/langfuse-terraform-gcp 星数(近 3 点)"
    x-axis ["2026-11-11", "2026-11-25", "2026-12-10"]
    y-axis "stars" 32 --> 35
    line [33, 34, 34]
```

2026-11-11 33 → 2026-12-10 34（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `53b52b948ec9` · [字段定义](../../DATASET.md)*
