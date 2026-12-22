# langfuse/terraform-provider-langfuse

⭐ 18 · Go · MIT · 推送 2026-12-16 · [GitHub](https://github.com/langfuse/terraform-provider-langfuse) · [官网](https://langfuse.com/) · 组织维护

**用 Terraform 以 IaC 方式管理 Langfuse 组织、项目与密钥**

社区维护的 Terraform Provider（Beta），通过声明式配置管理 Langfuse 平台资源：组织、项目、组织/项目 API 密钥、成员角色（含 SCIM 自动建用户）、LLM 连接（OpenAI、Bedrock、Azure、Vertex AI 等适配器）及 LLM-as-a-judge/代码评估器规则。面向使用 Infrastructure as Code 管理 Langfuse 的 DevOps 与平台工程师。部分资源（组织及其 API 密钥）依赖带 Enterprise Edition 许可证的自托管实例，Cloud 上不可用；支持 Terraform Registry 安装与本地开发构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 以 IaC 声明式管理组织、项目、API 密钥与成员角色
- 管理 LLM 连接，支持 openai/azure/bedrock/google-vertex-ai/anthropic 等适配器
- 成员资源通过 SCIM 端点自动创建不存在的用户
- 组织级资源需自托管 Enterprise Edition 实例的 Instance Management API

## 适用场景

- 用 Terraform 代码统一管理多个 Langfuse 项目与 API 密钥
- 批量配置团队成员的组织/项目角色
- 以代码方式维护各项目的 LLM API 连接配置

## 场景标签

 · 领域:LLM 基础设施/DevOps 工具

## 证据(README 行号)

> L3: A Terraform provider for managing Langfuse resources programmatically.
> L5: Langfuse is an open-source LLM engineering platform that provides observability, analytics, prompt management, and e

## 星数曲线

```mermaid
xychart-beta
    title "langfuse/terraform-provider-langfuse 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-23 18 → 2026-12-22 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `e382245a8a37` · [字段定义](../../DATASET.md)*
