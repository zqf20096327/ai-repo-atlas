# langfuse/langfuse-terraform-gcp

⭐ 34 · HCL · MIT · 推送 2026-12-07 · [GitHub](https://github.com/langfuse/langfuse-terraform-gcp) · 组织维护

**在 GCP 上一键部署 Langfuse LLM 可观测平台的 Terraform 模块**

由 Langfuse 官方维护的 Terraform 模块，面向需要在 Google Cloud 上自托管 Langfuse 的运维/平台工程师。通过两阶段 terraform apply 流程部署完整技术栈：VPC、GKE 集群、Cloud SQL PostgreSQL、Memorystore Redis、Cloud Storage、ClickHouse Operator 管理的集群、TLS 证书与 Cloud DNS，可选启用 Langfuse AI Gateway（独立 Ingress、620s 超时、Memorystore CA 证书挂载）。支持外部 ClickHouse、自定义环境变量注入，依赖 Terraform >=1.3 及 google/kubernetes/helm 等 provider；不提供从旧版模块的自动迁移。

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

- 两阶段 terraform apply 部署完整 GCP 技术栈（VPC/GKE/Cloud SQL/Redis/存储/DNS/TLS）
- ClickHouse 通过官方 Kubernetes Operator 管理，或可选外部 ClickHouse/ClickHouse Cloud
- 可选启用 Langfuse AI Gateway（专用 Ingress 与 SSL 证书）
- 通过 app_version 变量钉住 Langfuse 应用版本

## 适用场景

- 在企业 GCP 上以托管服务自托管 Langfuse 可观测平台
- 为 Langfuse 部署配置生产级数据库、缓存与对象存储
- 需要同时部署 Langfuse AI Gateway 的场景
- 通过外部 ClickHouse 复用已有的 ClickHouse Cloud 实例

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5: This repository contains a Terraform module for deploying Langfuse - the open-source LLM observability platform - on
> L6: This module aims to provide a production-ready, secure, and scalable deployment using managed services whenever poss

## 星数曲线

```mermaid
xychart-beta
    title "langfuse/langfuse-terraform-gcp 星数(近 3 点)"
    x-axis ["2026-11-08", "2026-11-25", "2026-12-08"]
    y-axis "stars" 32 --> 35
    line [33, 34, 34]
```

2026-11-08 33 → 2026-12-08 34（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `4247f19f3d63` · [字段定义](../../DATASET.md)*
