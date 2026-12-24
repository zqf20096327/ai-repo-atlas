# langfuse/langfuse-terraform-azure

⭐ 37 · HCL · MIT · 推送 2026-12-22 · [GitHub](https://github.com/langfuse/langfuse-terraform-azure) · 组织维护

**给 Azure 用户提供在 Azure 上一键部署 Langfuse 的 Terraform 模块**

该仓库是一个 Terraform 模块，用于在 Azure 上部署开源 LLM 可观测平台 Langfuse。模块创建 AKS 集群、PostgreSQL Flexible Server、Azure Managed Redis、存储账户、DNS 区域、Key Vault 与 Application Gateway（含 WAF 与 SSL 终止）等资源，并通过 Langfuse Helm chart v2 安装应用，ClickHouse 由官方 Kubernetes operator 部署，支持外接 ClickHouse、可选启用 Langfuse AI Gateway、自定义 TLS 证书与 Langfuse 版本固定。要求执行 terraform apply 的身份具备角色分配写权限，部署需两阶段 apply。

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

- 创建完整 Langfuse 栈：AKS、PostgreSQL、Managed Redis、存储、DNS、Key Vault、Application Gateway
- 通过 Helm chart v2 部署 Langfuse v4，app_version 显式固定版本
- 可选启用 Langfuse AI Gateway（网关域名、TLS、SSE 流式转发不缓冲）
- 支持外接 ClickHouse（如 ClickHouse Cloud）与自备 TLS 证书

## 适用场景

- 在 Azure 上用托管服务自托管 Langfuse 可观测平台
- 为团队的生产环境部署带 WAF 与高可用配置的 Langfuse 栈
- 在已有 ClickHouse 的环境中接入 Langfuse 部署

## 场景标签

 · 领域:LLM 基础设施/部署运维

## 证据(README 行号)

> L5: This repository contains a Terraform module for deploying Langfuse - the open-source LLM observability platform - on
> L82: The module deploys the Langfuse Helm chart v2 (`langfuse_helm_chart_version`), which ships Langfuse v4. The Langfus

## 星数曲线

```mermaid
xychart-beta
    title "langfuse/langfuse-terraform-azure 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-22", "2026-12-24"]
    y-axis "stars" 36 --> 39
    line [38, 37, 37]
```

2026-11-25 38 → 2026-12-24 37（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `bf2a07b850d4` · [字段定义](../../DATASET.md)*
