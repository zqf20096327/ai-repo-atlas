# GoogleCloudPlatform/genai-factory

⭐ 198 · HCL · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/GoogleCloudPlatform/genai-factory) · 组织维护

**在 GCP 上以 Terraform 部署生成式 AI 基础设施的蓝图集**

GenAI Factory 是一组面向 GCP 的端到端基础设施蓝图，使用 Terraform 与 Cloud Foundations Fabric 模块实现 IaC，遵循最小权限与共享 VPC 等安全实践。提供 10 个工厂（factories）：Gemini Enterprise Agent Platform、Agent Runtime、Cloud Run 部署、Vertex AI Model Garden 开源模型私有部署、NL2SQL agent、三种 RAG 架构（CloudSQL/AlloyDB/Vector Search）、Vector AI Search、Dialogflow CX 等。每个工厂分 0-prereqs 与 1-apps 两阶段，可复用已有网络栈，兼容 Cloud Foundation Fabric FAST。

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

- 10 个端到端 GCP 生成式 AI 基础设施蓝图
- Terraform + Cloud Foundations Fabric 模块实现 IaC
- 最小权限原则：无默认服务账号、原始角色最少化
- 支持通过 Private Service Connect 私有部署 Model Garden 开源模型

## 适用场景

- 在 GCP 上搭建带安全基线的 RAG 系统
- 私有化部署 Gemma 3 等开源模型
- 以自然语言查询 BigQuery 数据
- 部署并治理 agent 与 MCP 服务器

## 场景标签

`RAG` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: Genai-factory is a collection of **end-to-end blueprints to deploy generative AI infrastructures** in GCP, following
> L7: - Embraces IaC best practices. Infrastructure is implemented in Terraform, leveraging Terraform resources and Cloud 

## 星数曲线

```mermaid
xychart-beta
    title "GoogleCloudPlatform/genai-factory 星数(近 11 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-22", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 183 --> 199
    line [184, 185, 186, 190, 191, 192, 194, 195, 196, 198, 198]
```

2026-11-18 184 → 2026-12-17 198（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `3df645864b4e` · [字段定义](../../DATASET.md)*
