# GoogleCloudPlatform/genai-factory

⭐ 202 · HCL · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/GoogleCloudPlatform/genai-factory) · 组织维护

**在 GCP 上以 IaC 部署生成式 AI 基础设施的 Terraform 蓝图集**

GoogleCloudPlatform 维护的一组端到端蓝图，用 Terraform 与 Cloud Foundations Fabric 模块在 GCP 部署生成式 AI 基础设施。覆盖多种工厂（factories）：Agent Runtime、Cloud Run 单体部署、私有模型服务、NL2SQL、三种 RAG 架构、AI 搜索、Dialogflow 等。每个工厂分 0-prereqs 与 1-apps 两阶段：前者创建项目、服务账号、IAM 与共享 VPC 等网络栈，后者部署平台资源与示例应用。遵循最小权限原则（无默认服务账号），与 Cloud Foundation Fabric v62.0.0 兼容。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 端到端 Terraform 蓝图，含 0-prereqs/1-apps 两阶段部署结构
- 覆盖 Agent Runtime、RAG（Cloud SQL/AlloyDB/Vector Search）、NL2SQL 等多种工厂
- 遵循最小权限原则：无默认服务账号、基本角色、最小权限
- 支持通过 Private Service Connect 私有部署 Vertex AI Model Garden 开放模型

## 适用场景

- 在 GCP 上以安全基线快速搭建生成式 AI 应用的基础设施
- 部署私有化开放模型（如 Gemma 3）并经 Cloud Run 暴露
- 搭建基于 BigQuery 数据的自然语言查询 agent
- 为 RAG 应用预配置共享 VPC、IAM 与网络栈

## 场景标签

`RAG` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: Genai-factory is a collection of **end-to-end blueprints to deploy generative AI infrastructures** in GCP, following
> L7: - Embraces IaC best practices. Infrastructure is implemented in Terraform, leveraging Terraform resources and Cloud 

## 星数曲线

```mermaid
xychart-beta
    title "GoogleCloudPlatform/genai-factory 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 191 --> 203
    line [192, 194, 195, 196, 198, 199, 200, 201, 202, 202]
```

2026-12-04 192 → 2027-01-02 202（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `7f69b4f59d02` · [字段定义](../../DATASET.md)*
