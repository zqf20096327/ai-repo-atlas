# langfuse/langfuse-terraform-gcp

⭐ 34 · HCL · MIT · 推送 2026-12-18 · [GitHub](https://github.com/langfuse/langfuse-terraform-gcp) · 组织维护

**在 GCP 上一键部署 Langfuse 可观测平台的 Terraform 模块**

面向需要在 Google Cloud 上自托管 Langfuse（开源 LLM 可观测平台）的团队，提供生产就绪的 Terraform 模块。通过托管服务构建完整技术栈：VPC、GKE 集群、Cloud SQL PostgreSQL、Memorystore Redis、Cloud Storage、经官方 operator 部署的 ClickHouse（或外接 ClickHouse Cloud）、TLS 证书与 Cloud DNS、IAM 与防火墙规则。安装采用两阶段 apply：先建 DNS zone 与 GKE 集群，再应用全栈。支持通过变量升级 Langfuse 版本、启用 AI Gateway、注入自定义环境变量，默认开启删除保护。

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

- 两阶段 apply 的官方支持安装流程（先建集群后建全栈）
- ClickHouse 集群由官方 Kubernetes operator 管理，支持外接 ClickHouse Cloud
- 可选启用 Langfuse AI Gateway（独立 GKE Ingress 与专用 SSL 证书）
- 通过 app_version 变量显式固定并升级 Langfuse 应用版本

## 适用场景

- 在 GCP 上自托管 LLM 可观测平台 Langfuse
- 用 Terraform 声明式管理 Langfuse 全套云资源
- 需要可升级、带删除保护的生产部署

## 场景标签

 · 领域:LLM 基础设施/部署运维

## 证据(README 行号)

> L5: This repository contains a Terraform module for deploying Langfuse - the open-source LLM observability platform - on
> L6: This module aims to provide a production-ready, secure, and scalable deployment using managed services whenever poss
> L89: - Optional Langfuse AI gateway behind a dedicated GKE Ingress

## 星数曲线

```mermaid
xychart-beta
    title "langfuse/langfuse-terraform-gcp 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-12-21"]
    y-axis "stars" 32 --> 35
    line [33, 34, 34]
```

2026-11-22 33 → 2026-12-21 34（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7ef2f0cc22fa` · [字段定义](../../DATASET.md)*
