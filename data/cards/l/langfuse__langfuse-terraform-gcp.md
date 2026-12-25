# langfuse/langfuse-terraform-gcp

⭐ 34 · HCL · MIT · 推送 2026-12-22 · [GitHub](https://github.com/langfuse/langfuse-terraform-gcp) · 组织维护

**在 GCP 上一键部署 Langfuse 可观测平台的 Terraform 模块**

由 Langfuse 官方维护的 Terraform 模块，用于在 Google Cloud 上部署 Langfuse（开源 LLM 可观测平台）。通过托管服务搭建完整技术栈：VPC、GKE 集群、Cloud SQL PostgreSQL、Memorystore Redis、Cloud Storage、由官方 ClickHouse 运算符管理的集群（或外接 ClickHouse Cloud）、TLS 证书与 Cloud DNS、IAM 与防火墙规则。安装采用两阶段 apply：先建 DNS 与 GKE 集群，再应用全栈；可选启用 Langfuse AI Gateway（独立 Ingress、600 秒流式超时）。要求 Terraform >= 1.3 与自控域名，不支持旧版本就地迁移。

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

- 两阶段 terraform apply 部署流程（先建集群再全栈）
- 全托管组件：GKE、Cloud SQL PostgreSQL、Memorystore Redis、Cloud Storage
- ClickHouse 集群由官方 Kubernetes 运算符管理，支持外接 ClickHouse Cloud
- 可选启用 Langfuse AI Gateway（独立 Ingress 与 SSL 证书）

## 适用场景

- 在 GCP 上以托管服务部署生产级 Langfuse 环境
- 将 Langfuse 部署嵌入企业现有 Terraform 配置与流水线
- 为已部署 Langfuse 接入 AI Gateway 管理对 LLM 提供方的调用
- 通过 external_clickhouse 复用已有的 ClickHouse Cloud 实例

## 场景标签

 · 领域:LLM 基础设施/部署运维

## 证据(README 行号)

> L5: This repository contains a Terraform module for deploying Langfuse - the open-source LLM observability platform - on
> L6: This module aims to provide a production-ready, secure, and scalable deployment using managed services whenever poss
> L142: Set `enable_ai_gateway = true` to deploy the Langfuse AI gateway alongside Langfuse (off by default, requires Helm

## 星数曲线

```mermaid
xychart-beta
    title "langfuse/langfuse-terraform-gcp 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 33 --> 35
    line [34, 34]
```

2026-11-26 34 → 2026-12-25 34（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `03a39a8b093d` · [字段定义](../../DATASET.md)*
