# langfuse/langfuse-terraform-azure

⭐ 37 · HCL · MIT · 推送 2026-12-22 · [GitHub](https://github.com/langfuse/langfuse-terraform-azure) · 组织维护

**在 Azure 上一键部署 Langfuse LLM 可观测平台的 Terraform 模块**

由 Langfuse 官方维护的 Terraform 模块，将开源 LLM 可观测平台 Langfuse 部署到 Azure：创建资源组、VNet、AKS 集群、PostgreSQL Flexible Server、Azure Managed Redis、存储账户、DNS 区与 Key Vault、带 WAF 的 Application Gateway 等完整栈。通过 Langfuse Helm chart v2 安装应用（v4），内置 ClickHouse operator 与 cert-manager，支持外部 ClickHouse、AI Gateway（SSE 流式转发、620s 超时）与应用版本锁定。要求 Terraform >=1.3、azurerm >=5.0，执行者需 Owner/User Access Administrator 权限，提供 0.4.x→1.x 迁移说明。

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

- 使用 Azure 托管服务构建生产级部署：AKS、PostgreSQL、Managed Redis、Blob Storage、Application Gateway
- 两阶段 apply 为官方支持流程：先建 AKS/DNS，再应用全栈
- 可选启用 Langfuse AI Gateway：禁用响应缓冲以增量转发 LLM 提供方的 SSE 流
- 支持外部 ClickHouse（如 ClickHouse Cloud）与私有端点隔离网络

## 适用场景

- 在企业 Azure 订阅中以基础设施即代码方式自托管 Langfuse
- 为 LLM 应用搭建带私有端点与 WAF 的可观测平台
- 需要将 Langfuse 版本固定并纳入 CI/CD 管线部署

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5: This repository contains a Terraform module for deploying Langfuse - the open-source LLM observability platform - on
> L6: This module aims to provide a production-ready, secure, and scalable deployment using managed services whenever poss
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `1811804865ab` · [字段定义](../../DATASET.md)*
