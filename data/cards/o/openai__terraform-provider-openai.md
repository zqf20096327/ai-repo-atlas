# openai/terraform-provider-openai

⭐ 48 · Go Template · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/openai/terraform-provider-openai) · 组织维护

**用 Terraform 管理组织级 OpenAI 资源的官方 provider**

OpenAI 官方维护的 Terraform provider，覆盖四类 API 受众：管理 API（项目/用户/组/角色/服务账号/证书/速率限制/消费告警）、项目级 webhook API、workspace 与 tenant API（Codex 与 ChatGPT workspace 的 workload identity provider 及联邦规则）。按受众分凭据路由：OPENAI_ADMIN_KEY、OPENAI_API_KEY、OPENAI_WORKSPACE_ADMIN_KEY、OPENAI_TENANT_ADMIN_KEY 各自仅发送到对应端点，不做跨凭据重试。Webhook 与 workload identity 管理处于 beta，schema 可能变动。需 Terraform CLI 1.0+。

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

- 四类 API 受众的凭据按字段/环境变量严格路由，不互相替代
- 管理组织与项目资源的 Terraform resource/data source（文档见 docs/）
- 支持 custom base_url 与 workspace/tenant 独立端点配置
- 显式 admin_api_key 属性已弃用，推荐环境变量注入

## 适用场景

- 以基础设施即代码方式管理 OpenAI 组织的项目、用户、角色与速率限制
- 用 Terraform 创建和轮转组织级或项目级 webhook endpoint
- 为 ChatGPT workspace/API 组织配置 workload identity provider 与联邦规则

## 场景标签

 · 领域:开发运维/IaC

## 证据(README 行号)

> L3: The OpenAI Terraform provider manages resources across four API audiences:
> L7:  accounts, certificates, rate limits, spend alerts, and webhook endpoints.
> L26: - Terraform CLI 1.0 or later

## 星数曲线

```mermaid
xychart-beta
    title "openai/terraform-provider-openai 星数(近 10 点)"
    x-axis ["2026-12-02", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-17", "2026-12-20", "2026-12-26", "2026-12-31", "2027-01-01"]
    y-axis "stars" 44 --> 50
    line [45, 46, 45, 46, 48, 47, 48, 49, 48, 48]
```

2026-12-02 45 → 2027-01-01 48（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `196cb57dda9e` · [字段定义](../../DATASET.md)*
