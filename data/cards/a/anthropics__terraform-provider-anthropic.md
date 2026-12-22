# anthropics/terraform-provider-anthropic

⭐ 79 · Go · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/anthropics/terraform-provider-anthropic) · 组织维护

**Anthropic 官方 Terraform Provider：以代码管理 Claude 组织与资源**

Anthropic 官方维护的 Terraform provider，将 Anthropic 组织与 Claude Managed Agents 资源作为代码管理。通过 terraform init 从 Terraform Registry 安装，source 地址固定为 anthropics/anthropic，官方警示其他来源的 provider 可能读取凭据。凭据支持 workload identity federation、ant CLI 登录或 ANTHROPIC_API_KEY。要求 Terraform 1.0+（write-only secrets 需 1.11+），examples 目录提供完整配置。当前为公开 beta，可能存在破坏性变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 以代码方式管理 Anthropic 组织与 Claude Managed Agents 资源
- terraform init 自动从 Terraform Registry 安装
- 三种凭据方式：workload identity federation / ant CLI / ANTHROPIC_API_KEY
- examples 目录提供完整配置示例

## 适用场景

- 以 IaC 方式管理团队的 Anthropic 组织配置
- 在 CI 流水线中用 workload identity 管理 Claude 资源
- 将 Claude Managed Agents 纳入 Terraform 统一管理

## 场景标签

 · 领域:基础设施即代码/开发者工具

## 证据(README 行号)

> L10: The Anthropic Terraform provider manages your Anthropic organization and your Claude Managed Agents resources as co
> L19: `terraform init` installs the provider from the Terraform Registry for any configuration that uses `source = "anthr

## 星数曲线

```mermaid
xychart-beta
    title "anthropics/terraform-provider-anthropic 星数(近 13 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 29 --> 83
    line [33, 52, 57, 60, 66, 68, 69, 71, 72, 74, 76, 77, 79]
```

2026-12-05 33 → 2026-12-22 79（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `160ea79261a7` · [字段定义](../../DATASET.md)*
