# langchain-ai/terraform

⭐ 25 · HCL · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/langchain-ai/terraform) · 组织维护

**在 AWS/Azure/GCP/OpenShift 部署 LangSmith 自托管的 Terraform 模块**

langchain-ai 官方仓库，将 LangSmith（LangChain 的可观测性、评估与 prompt 工程平台）自托管部署打包为可复用 Terraform 模块：覆盖网络、集群、数据库、缓存、对象存储、密钥、DNS 等云基础，并通过 Helm chart 安装应用。面向在企业自有云账户运行 LangSmith 的企业客户。提供两段式部署（infra/ 配云基础，Helm 脚本装应用）、各云的密钥流转、规模配置与负载压测工具。注意：自托管模块处于活跃开发期，不保证稳定性，不接受外部 issue/贡献，需通过客户支持渠道反馈。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- AWS/Azure/GCP 为 GA，OpenShift 为 Preview，另有 kubeadm/k3s 参考示例
- 两段式部署：Terraform 配置云基础 + Helm 安装 LangSmith chart
- 各云密钥流转（SSM/Key Vault/Secret Manager → Kubernetes Secrets）
- 支持 LangGraph Platform、Fleet、Insights、Polly 等企业功能开关

## 适用场景

- 在企业自有 AWS/Azure/GCP 账户中自托管 LangSmith 生产环境
- 用 langsmith-sizing/load-test 根据负载生成部署规格并验证
- 用 BYOC 模块搭建客户侧 IAM 与 VPC

## 场景标签

 · 领域:LLM 基础设施/部署运维

## 证据(README 行号)

> L3: Terraform modules for deploying **LangSmith Self-Hosted** on AWS, Azure, GCP, and OpenShift.
> L5: LangSmith is LangChain's observability, evaluation, and prompt-engineering platform. This repository packages the cl
> L18: Enterprise customers running LangSmith in their own cloud account or OpenShift cluster. If you are evaluating Self-

## 星数曲线

```mermaid
xychart-beta
    title "langchain-ai/terraform 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-10", "2026-12-26"]
    y-axis "stars" 23 --> 26
    line [24, 25, 25]
```

2026-11-27 24 → 2026-12-26 25（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `b2068533991f` · [字段定义](../../DATASET.md)*
