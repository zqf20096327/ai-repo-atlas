# langfuse/langfuse-terraform-aws

⭐ 69 · HCL · MIT · 推送 2026-12-14 · [GitHub](https://github.com/langfuse/langfuse-terraform-aws) · 组织维护

**在 AWS 上部署 Langfuse LLM 观测平台的 Terraform 模块**

Langfuse 官方维护的 Terraform 模块，在 AWS 上部署开源 LLM 可观测平台 Langfuse：创建 EKS（Fargate）、VPC、Route53 DNS 与 ACM 证书，支持复用既有 VPC；可选启用 AI Gateway、基于代码的 eval Lambda 执行器（隔离 VPC）、AI 功能所需的模型接入（Bedrock/Anthropic/OpenAI）及 Agent 沙箱 MicroVM。README 记录了首次安装的 CoreDNS 与 ClickHouse PVC 竞态问题及修复命令；不构建 MicroVM 镜像。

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

- 一条 module 调用在 AWS 上创建 Langfuse 完整部署栈（EKS Fargate/VPC/DNS/证书）
- 可选启用代码 eval Lambda 执行器，运行在无互联网出口的隔离 VPC 中
- 支持 Bedrock/Anthropic/OpenAI 作为 AI 功能模型提供方，密钥存于 Kubernetes secret
- 可选 Agent 沙箱基于 Lambda MicroVM 运行不可信代码

## 适用场景

- 在自有 AWS 账号中自托管 Langfuse 生产环境
- 在已有 VPC 中部署 Langfuse 并保持高可用
- 为 Langfuse 的 AI 功能（Agent、Ask AI）配置模型接入与沙箱

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: # AWS Langfuse Terraform module
> L5: This repository contains a Terraform module for deploying Langfuse - the open-source LLM observability platform - on
> L96: When `enable_ai_gateway = true`, the module also deploys the Langfuse AI gateway in EKS Fargate behind a dedicated 

## 星数曲线

```mermaid
xychart-beta
    title "langfuse/langfuse-terraform-aws 星数(近 6 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-12-04", "2026-12-07", "2026-12-18", "2026-12-21"]
    y-axis "stars" 64 --> 70
    line [65, 66, 67, 68, 69, 69]
```

2026-11-22 65 → 2026-12-21 69（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `655d8cef7c85` · [字段定义](../../DATASET.md)*
