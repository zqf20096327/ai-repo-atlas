# langfuse/langfuse-terraform-aws

⭐ 69 · HCL · MIT · 推送 2026-12-27 · [GitHub](https://github.com/langfuse/langfuse-terraform-aws) · 组织维护

**在 AWS 上一键部署 Langfuse 可观测平台的 Terraform 模块**

Terraform 模块，在 AWS 上通过 EKS Fargate、Helm 部署开源 LLM 可观测平台 Langfuse，覆盖 Route53 DNS、ACM 证书、VPC（新建或复用现有 VPC）等基础设施。提供可配置的容器资源分配、代码评估 Lambda 执行器（隔离 VPC）、AI 功能接入（可配置 Anthropic/OpenAI key 或 Bedrock 凭证链，含 IAM 权限授予）以及 Lambda MicroVM agent 沙箱。文档说明首装的 CoreDNS 与 ClickHouse 调度竞态问题的处理步骤，并给出模块升级时的状态迁移说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Terraform 模块方式在 AWS 上部署 Langfuse（EKS Fargate + Helm）
- 支持新建 VPC 或接入已有 VPC，自动处理子网 Kubernetes 标签
- 可选启用代码评估执行器与 agent 沙箱（隔离 VPC、deny-all 安全组）
- AI 功能支持 Anthropic/OpenAI key 或 Bedrock 凭证链与 IAM 权限配置

## 适用场景

- 在 AWS 自托管 Langfuse 做 LLM 应用可观测
- 用基础设施即代码方式管理 Langfuse 生产部署
- 为 Langfuse 的 AI 功能与 agent 沙箱配置隔离的执行环境

## 场景标签

 · 领域:LLM 基础设施/部署运维

## 证据(README 行号)

> L5: This repository contains a Terraform module for deploying Langfuse - the open-source LLM observability platform - on
> L6: This module aims to provide a production-ready, secure, and scalable deployment using managed services whenever poss

## 星数曲线

```mermaid
xychart-beta
    title "langfuse/langfuse-terraform-aws 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-04", "2026-12-07", "2026-12-18", "2026-12-29"]
    y-axis "stars" 65 --> 70
    line [66, 67, 68, 69, 69]
```

2026-11-30 66 → 2026-12-29 69（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `f14be81c49b4` · [字段定义](../../DATASET.md)*
