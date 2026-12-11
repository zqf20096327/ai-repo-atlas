# langfuse/langfuse-terraform-aws

⭐ 68 · HCL · MIT · 推送 2026-12-07 · [GitHub](https://github.com/langfuse/langfuse-terraform-aws) · 组织维护

**在 AWS 上以 Terraform 一键部署 Langfuse 观测平台的模块**

Langfuse 官方维护的 Terraform 模块，用于在 AWS 上部署其 LLM observability 平台：创建 EKS（Fargate）、RDS、S3、EFS 等托管服务，通过 Helm provider 安装 Langfuse，自动配置 Route53 DNS 与 ACM 证书；支持复用已有 VPC、可配置容器资源配额，并可选启用代码评测执行器（隔离 VPC 内的 Lambda）、AI 功能（应用内 agent 与 Ask AI，支持 Bedrock/Anthropic/OpenAI）及 agent 沙箱（Lambda MicroVM）。README 还列出首次安装的两类竞态问题与处理命令。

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

- 通过 Terraform 模块在 AWS 上部署 Langfuse 全栈（EKS/Helm/Route53/ACM）
- 可选 enable_code_based_eval_executors：租户隔离 Lambda 运行 Python/TS 评测代码
- 可选 AI 功能与 Bedrock IAM 权限配置（InvokeModel/InvokeModelWithResponseStream）
- agent 沙箱经 Lambda MicroVM 与 deny-all 安全组隔离执行不受信代码

## 适用场景

- 在自有 AWS 账户中自托管 Langfuse LLM 观测平台
- 生产环境用托管服务搭建可伸缩的 Langfuse 部署
- 为 Langfuse 评测与 agent 代码执行配置隔离运行环境

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5: This repository contains a Terraform module for deploying Langfuse - the open-source LLM observability platform - on
> L96: When `enable_ai_gateway = true`, the module also deploys the Langfuse AI gateway in EKS Fargate behind a dedicated 
> L113: Set `enable_code_based_eval_executors = true` to enable Python and TypeScript code evaluators. The module creates 

## 星数曲线

```mermaid
xychart-beta
    title "langfuse/langfuse-terraform-aws 星数(近 5 点)"
    x-axis ["2026-11-12", "2026-11-26", "2026-12-04", "2026-12-07", "2026-12-11"]
    y-axis "stars" 64 --> 69
    line [65, 66, 67, 68, 68]
```

2026-11-12 65 → 2026-12-11 68（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `3e96b804a02c` · [字段定义](../../DATASET.md)*
