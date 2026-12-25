# langchain-ai/terraform

⭐ 25 · HCL · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/langchain-ai/terraform) · 组织维护

**给企业客户在自有云上部署 LangSmith 的 Terraform 模块集**

langchain-ai 官方维护的 Terraform 模块仓库，用于将 LangSmith Self-Hosted（LangChain 的可观测性、评测与提示工程平台）部署到 AWS/Azure/GCP/OpenShift。模块打包网络、集群、数据库、缓存、对象存储、密钥与 DNS 等云基础，并以 Helm chart 完成应用部署，采用两阶段流程：infra/ 供给云资源，随后执行 Helm 部署脚本。提供按云区分的密钥处理、规模配置档、负载测算工具与企业功能开关。注意：自托管模块处于活跃开发期，不接受 GitHub issue 与外部贡献，OpenShift 为 Preview。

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

- 覆盖 AWS(AKS/EKS/GKE)、Azure、GCP、OpenShift 四类目标，含 BYOC IAM/VPC 模块
- 两阶段部署：infra/ 供给云基础，Helm 脚本安装 LangSmith chart
- 按云区分的密钥流转（SSM/Key Vault/Secret Manager → Kubernetes Secret）
- utils/langsmith-sizing 与 langsmith-load-test 依据负载生成并验证规模方案

## 适用场景

- 在企业自有 AWS/Azure/GCP 账户中架设生产级 LangSmith
- 在 OpenShift 集群上试用自托管部署（Preview）
- 用 Lite 模块在单机上跑多租户追踪环境
- 按预估负载生成容量规划与部署参数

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
    x-axis ["2026-11-26", "2026-12-10", "2026-12-25"]
    y-axis "stars" 23 --> 26
    line [24, 25, 25]
```

2026-11-26 24 → 2026-12-25 25（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c5bdb4dce30a` · [字段定义](../../DATASET.md)*
