# pinecone-io/pulumi-pinecone-byoc

⭐ 15 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/pinecone-io/pulumi-pinecone-byoc) · 组织维护

**在企业自有云账号中部署 Pinecone 向量数据库的 Pulumi 工具**

Pinecone 官方 BYOC（Bring Your Own Cloud）部署工具：通过 bootstrap 脚本或 Pulumi 项目在用户的 AWS、GCP 或 Azure 账号中部署 Pinecone 集群。控制平面采用拉取式模型，索引操作由集群内组件持续拉取执行，客户数据不出自有云账号，仅指标与集群状态回传 Pinecone。提供交互式安装向导、云配额预检查、配置选项表（区域/VPC/删除保护等）及 pulumi_pinecone_byoc Python 包供接入既有基础设施。部署需 Python 3.12+、uv、Pulumi、kubectl、Pinecone CLI 及对应云 CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 交互式 bootstrap 脚本生成完整 Pulumi 项目并部署
- 拉取式架构：数据留在用户云账号，仅回传运维指标
- 支持 AWS/GCP/Azure 三云的区域、VPC、删除保护等配置
- 提供 pulumi_pinecone_byoc Python 包编程接入

## 适用场景

- 在自有云账号中部署并管理 Pinecone 集群
- 要求数据不出自有云账号的合规部署
- 将 Pinecone 部署整合进既有 Pulumi 基础设施代码

## 场景标签

 · 领域:云基础设施/向量数据库部署

## 证据(README 行号)

> L5: Deploy Pinecone in your own cloud account (AWS, GCP, or Azure) with full control over your infrastructure.
> L78: Pinecone BYOC uses a **pull-based model** for control plane operations:

## 星数曲线

```mermaid
xychart-beta
    title "pinecone-io/pulumi-pinecone-byoc 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-03 15 → 2027-01-02 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `551a44054a64` · [字段定义](../../DATASET.md)*
