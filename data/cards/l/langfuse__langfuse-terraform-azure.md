# langfuse/langfuse-terraform-azure

⭐ 38 · HCL · MIT · 推送 2026-12-03 · [GitHub](https://github.com/langfuse/langfuse-terraform-azure) · 组织维护

**在 Azure 上一键部署 Langfuse 自托管栈的 Terraform 模块**

面向需要在 Azure 上自托管 Langfuse（开源 LLM 可观测平台）的工程团队：模块以 Terraform 声明整套资源，包括 AKS 集群、PostgreSQL、Azure Managed Redis、存储账户、Key Vault、DNS 区域与带 WAF 的 Application Gateway，并通过 Helm chart v2 部署 Langfuse v4 及 ClickHouse operator、cert-manager 等前置组件。支持外部 ClickHouse（BYO）、可选启用 Langfuse AI Gateway（含 SSE 流式转发与花费限额配置）。安装采用两阶段 apply：先建 DNS 与 AKS，再应用全栈；升级到 1.x 不自动迁移数据，需自行完成 chart v1→v2 与 v3→v4 迁移。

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

- 一条 Terraform 模块创建完整 Langfuse 自托管栈（AKS/PostgreSQL/Redis/存储/网关/Key Vault/DNS）
- 可选 enable_ai_gateway 部署 Langfuse AI Gateway，支持 SSE 流式响应与花费限额计数
- 支持外部 ClickHouse（如 ClickHouse Cloud）的 bring-your-own 模式
- TLS 证书经 Key Vault + Application Gateway 管理，默认自签名可换自定义证书

## 适用场景

- 在企业 Azure 订阅中生产级自托管 Langfuse 可观测平台
- 为 LLM 应用搭建带 AI Gateway 与花费限额的自托管网关
- 以基础设施即代码方式管理 Langfuse 部署的版本升级与资源规格

## 场景标签

 · 领域:LLM 基础设施/部署运维

## 证据(README 行号)

> L5: This repository contains a Terraform module for deploying Langfuse - the open-source LLM observability platform - on
> L93: By default the Langfuse Helm chart v2 deploys a ClickHouse cluster into the AKS cluster through the official ClickH

## 星数曲线

```mermaid
xychart-beta
    title "langfuse/langfuse-terraform-azure 星数(近 4 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-12-07"]
    y-axis "stars" 35 --> 39
    line [36, 37, 38, 38]
```

2026-11-07 36 → 2026-12-07 38（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `77d8421b24c2` · [字段定义](../../DATASET.md)*
