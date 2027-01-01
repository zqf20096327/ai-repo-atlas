# langfuse/langfuse-terraform-azure

⭐ 38 · HCL · MIT · 推送 2026-12-28 · [GitHub](https://github.com/langfuse/langfuse-terraform-azure) · 组织维护

**在 Azure 上以 Terraform 部署 Langfuse 的官方模块**

面向需要在 Azure 自托管 Langfuse（开源 LLM 可观测平台）的团队：该 Terraform 模块一键创建完整栈，包括 AKS 集群、PostgreSQL Flexible Server、Azure Managed Redis、存储账户、Key Vault、DNS 区域与带 WAF 的 Application Gateway，并通过 Helm chart 部署 Langfuse v4（含 ClickHouse operator 与 cert-manager）。支持外部 ClickHouse、可选 Langfuse AI gateway Ingress、自签名或自带 TLS 证书。安装采用两阶段 apply：先建 AKS 与 DNS，再应用全栈；要求 terraform>=1.3 与 Owner/User Access Administrator 权限。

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

- 一个模块创建完整 Langfuse Azure 栈（AKS/PostgreSQL/Redis/存储/网关/Key Vault/DNS）
- 可选启用 Langfuse AI gateway（支持 SSE 流式转发、620s 超时、消费限额计数）
- 默认通过 ClickHouse operator 部署集群内 ClickHouse，也支持外部 ClickHouse
- 支持通过 app_version 变量固定或升级 Langfuse 版本

## 适用场景

- 在 Azure 上生产级自托管 Langfuse 做团队 LLM 可观测
- 用外部 ClickHouse Cloud 搭配自托管 Langfuse
- 需要私有网络、WAF 与 TLS 的合规部署

## 场景标签

 · 领域:LLM 基础设施/部署工具

## 证据(README 行号)

> L5: This repository contains a Terraform module for deploying Langfuse - the open-source LLM observability platform - on
> L10: 1. Set up the module with the settings that suit your needs. A minimal installation requires a `domain` which is un
> L82: The module deploys the Langfuse Helm chart v2 (`langfuse_helm_chart_version`), which ships Langfuse v4. The Langfus

## 星数曲线

```mermaid
xychart-beta
    title "langfuse/langfuse-terraform-azure 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-22", "2026-12-31", "2027-01-01"]
    y-axis "stars" 36 --> 39
    line [38, 37, 38, 38]
```

2026-12-02 38 → 2027-01-01 38（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `6ec6093578e2` · [字段定义](../../DATASET.md)*
