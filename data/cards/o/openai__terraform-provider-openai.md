# openai/terraform-provider-openai

⭐ 47 · Go Template · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/openai/terraform-provider-openai) · 组织维护

**OpenAI 官方 Terraform provider：以 IaC 管理组织/项目资源**

OpenAI 官方维护的 Terraform provider，覆盖四类 API 受众：Admin API（管理项目、用户、组、角色、服务账号、证书、速率限制、消费告警）、project 范围 webhook API（beta）、workspace API 与 tenant API（Codex/ChatGPT workspace 的 workload identity provider 与联邦规则，beta）。凭据按受众路由，不同 key 不可互相替代，显式 admin_api_key 配置已标记弃用并建议改用环境变量。要求 Terraform CLI 1.0+，资源文档位于 docs/。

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

- 管理组织资源：项目、用户、组、角色、服务账号、速率限制与消费告警
- 四类 API 受众凭据按字段路由，缺失时报出所需属性与环境变量
- webhook 与 workload identity 管理（beta）含 Kubernetes 部署示例
- 支持 OPENAI_PROJECT_ID 项目头与自定义 base_url 配置

## 适用场景

- 用 Terraform 代码管理 OpenAI 组织的项目、用户与角色
- 声明式配置 webhook 端点与事件类型
- 管理 ChatGPT workspace/API 组织的 workload identity provider

## 场景标签

 · 领域:基础设施即代码/云资源管理

## 证据(README 行号)

> L1: # Terraform Provider for OpenAI
> L3: The OpenAI Terraform provider manages resources across four API audiences:
> L5: - The OpenAI Administration API

## 星数曲线

```mermaid
xychart-beta
    title "openai/terraform-provider-openai 星数(近 8 点)"
    x-axis ["2026-11-19", "2026-11-26", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-17", "2026-12-18"]
    y-axis "stars" 42 --> 49
    line [43, 45, 46, 45, 46, 48, 47, 47]
```

2026-11-19 43 → 2026-12-18 47（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `b5c2c98ca73a` · [字段定义](../../DATASET.md)*
