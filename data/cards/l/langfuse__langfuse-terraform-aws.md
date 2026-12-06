# langfuse/langfuse-terraform-aws

⭐ 67 · HCL · MIT · 推送 2026-12-03 · [GitHub](https://github.com/langfuse/langfuse-terraform-aws) · 组织维护

**在 AWS 上一键部署 Langfuse LLM 可观测平台的 Terraform 模块**

Langfuse 官方维护的 Terraform 模块，在 AWS 上以托管服务部署 Langfuse（开源 LLM 可观测平台）：创建 EKS Fargate 集群，可选复用已有 VPC，自动处理 Route53 DNS、ACM 证书与子网标记。资源分配可配置（默认 Langfuse 容器 2 CPU/4GiB）。可选启用代码评测执行器（隔离 VPC 中的 Lambda）、AI 功能（应用内 Agent 与 Ask AI，支持 Bedrock/Anthropic/OpenAI 模型）及 Agent 沙箱 MicroVM。文档列出首次安装的 CoreDNS 与 ClickHouse 调度竞态问题及处理命令。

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

- Terraform 模块在 AWS 托管服务上部署 Langfuse 全栈
- 支持复用已有 VPC 并自动配置子网标签与 DNS
- 可选代码评测执行器：租户隔离 Lambda 运行 Python/TypeScript 评估代码
- AI 功能支持 Bedrock/Anthropic/OpenAI 模型与 Agent 沙箱 MicroVM

## 适用场景

- 在自有 AWS 账户中自托管 Langfuse 可观测平台
- 复用现有 VPC 部署并保持高可用多可用区布局
- 启用代码评测执行器运行隔离的评估任务

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5: This repository contains a Terraform module for deploying Langfuse - the open-source LLM observability platform - on
> L96: When `enable_ai_gateway = true`, the module also deploys the Langfuse AI gateway in EKS Fargate behind a dedicated 

## 星数曲线

```mermaid
xychart-beta
    title "langfuse/langfuse-terraform-aws 星数(近 5 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-26", "2026-12-04", "2026-12-06"]
    y-axis "stars" 63 --> 68
    line [64, 65, 66, 67, 67]
```

2026-11-06 64 → 2026-12-06 67（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `46a48064ef53` · [字段定义](../../DATASET.md)*
