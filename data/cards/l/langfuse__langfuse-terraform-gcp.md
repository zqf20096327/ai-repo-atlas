# langfuse/langfuse-terraform-gcp

⭐ 34 · HCL · MIT · 推送 2026-12-28 · [GitHub](https://github.com/langfuse/langfuse-terraform-gcp) · 组织维护

**在 GCP 上一键部署 Langfuse 的 Terraform 模块**

Langfuse 官方维护的 Terraform 模块，通过托管服务在 Google Cloud 上部署完整的 Langfuse LLM 可观测性栈：创建 VPC、GKE 集群、Cloud SQL PostgreSQL、Memorystore Redis、Cloud Storage 存储桶，并通过官方 ClickHouse Kubernetes Operator 部署 ClickHouse 集群（或接入外部 ClickHouse/ClickHouse Cloud）。可选启用 Langfuse AI Gateway（独立 GKE Ingress，620s 后端超时支持流式响应）。安装采用两阶段 apply 的固定流程，需先启用 9 项 GCP API 并由用户自备域名。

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

- 通过 Langfuse Helm chart v2 部署 Langfuse v4，app_version 显式锁定应用版本
- 可选启用 Langfuse AI Gateway（独立 Ingress 与 SSL 证书）
- 支持外部 ClickHouse（如 ClickHouse Cloud）与多种 ClickHouse 参数化配置
- 提供 additional_env 注入自定义环境变量

## 适用场景

- 在 GCP 上以托管服务部署生产环境 Langfuse
- 自建 Langfuse 实例并接入已有的外部 ClickHouse
- 部署 Langfuse 并同时启用其 AI Gateway

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5: This repository contains a Terraform module for deploying Langfuse - the open-source LLM observability platform - on
> L89: - Optional Langfuse AI gateway behind a dedicated GKE Ingress
> L142: Set `enable_ai_gateway = true` to deploy the Langfuse AI gateway alongside Langfuse (off by default, requires Helm

## 星数曲线

```mermaid
xychart-beta
    title "langfuse/langfuse-terraform-gcp 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 33 --> 35
    line [34, 34]
```

2026-12-03 34 → 2027-01-02 34（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `26b47f474dc9` · [字段定义](../../DATASET.md)*
