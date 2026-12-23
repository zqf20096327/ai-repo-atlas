# langfuse/langfuse-terraform-aws

⭐ 69 · HCL · MIT · 推送 2026-12-22 · [GitHub](https://github.com/langfuse/langfuse-terraform-aws) · 组织维护

**在 AWS 上以 Terraform 模块形式部署 Langfuse 可观测平台**

面向需要在自有 AWS 账号中自托管 Langfuse 的团队：该 Terraform 模块在 EKS（Fargate）上部署开源 LLM 可观测平台 Langfuse，使用托管服务（Route53、ACM、EFS、Lambda 等）组成生产级部署。支持复用已有 VPC、可选启用 AI 网关、代码评测 Lambda 执行器、AI 功能（agent 与 Ask AI 所需的实例级模型）以及 Lambda MicroVM agent 沙箱。文档说明了首装时 CoreDNS 与 ClickHouse PVC 的调度竞态问题及处理命令。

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

- 一键 Terraform 模块在 EKS Fargate 上部署 Langfuse 全栈
- 支持复用已有 VPC 与子网，并自动打 Kubernetes 所需子网标签
- 可选启用 AI 网关、代码评测执行器与 Lambda MicroVM agent 沙箱
- AI 功能支持 Bedrock、Anthropic、OpenAI 等模型来源配置

## 适用场景

- 在企业自有 AWS 账号中自托管 Langfuse 可观测平台
- 复用既有 VPC 与子网部署 Langfuse
- 为 Langfuse 的 agent 与代码评测功能配置隔离执行环境

## 场景标签

 · 领域:LLM 基础设施/部署运维

## 证据(README 行号)

> L5: This repository contains a Terraform module for deploying Langfuse - the open-source LLM observability platform - on
> L96: When `enable_ai_gateway = true`, the module also deploys the Langfuse AI gateway in EKS Fargate behind a dedicated 
> L147: Langfuse's AI features — the in-app agent and Ask AI in the filter search bar — need one

## 星数曲线

```mermaid
xychart-beta
    title "langfuse/langfuse-terraform-aws 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-12-04", "2026-12-07", "2026-12-18", "2026-12-23"]
    y-axis "stars" 64 --> 70
    line [65, 66, 67, 68, 69, 69]
```

2026-11-24 65 → 2026-12-23 69（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `ab8948e22bba` · [字段定义](../../DATASET.md)*
