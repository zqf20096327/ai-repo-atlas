# langfuse/langfuse-terraform-azure

⭐ 38 · HCL · MIT · 推送 2026-12-07 · [GitHub](https://github.com/langfuse/langfuse-terraform-azure) · 组织维护

**在 Azure 上一键部署 Langfuse 可观测平台的 Terraform 模块**

面向需要自托管 Langfuse 的团队：以 Terraform 模块形式在 Azure 上创建完整部署栈，包括 AKS 集群、PostgreSQL Flexible Server、Azure Managed Redis、存储账户、Key Vault、DNS 区域与应用网关（含 WAF 与 SSL 终结）。默认通过 Helm chart v2 部署 Langfuse v4 及 ClickHouse operator；支持外部 ClickHouse、可启用的 AI Gateway Ingress（SSE 流式转发、620s 超时）、可选 DDoS 防护与 LLM API 凭据加密密钥。要求两阶段 apply（先建 AKS 集群），并提供 0.4.x→1.x 升级说明。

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

- Terraform 模块创建含 AKS/PostgreSQL/Redis/存储/应用网关的完整 Langfuse 栈
- 可选启用 Langfuse AI Gateway Ingress，关闭响应缓冲以支持 SSE 流式转发
- 支持 in-cluster ClickHouse（operator 部署）或外部 ClickHouse
- 默认自签名证书入 Key Vault，支持自带 PKCS#12 证书

## 适用场景

- 在 Azure 上生产环境自托管 Langfuse 可观测平台
- 需要 WAF、私有端点与高可用数据库的企业部署
- 为 Langfuse 配套部署 AI 网关并对接托管 Redis

## 场景标签

 · 领域:LLM 基础设施/部署运维

## 证据(README 行号)

> L5: This repository contains a Terraform module for deploying Langfuse - the open-source LLM observability platform - on
> L8: ## Usage
> L145: - Azure Kubernetes Service (AKS) cluster with:

## 星数曲线

```mermaid
xychart-beta
    title "langfuse/langfuse-terraform-azure 星数(近 2 点)"
    x-axis ["2026-11-13", "2026-12-12"]
    y-axis "stars" 37 --> 39
    line [38, 38]
```

2026-11-13 38 → 2026-12-12 38（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `a984d4a43e4a` · [字段定义](../../DATASET.md)*
