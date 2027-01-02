# anthropics/terraform-provider-anthropic

⭐ 86 · Go · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/anthropics/terraform-provider-anthropic) · 组织维护

**以代码方式管理 Anthropic 组织与 Claude 托管 Agent 的 Terraform 提供者**

Anthropic 官方 Terraform 提供者，将 Anthropic 组织与 Claude Managed Agents 资源以基础设施即代码方式管理，通过 terraform init 从 Terraform Registry 安装。凭据支持三种方式：流水线中的 workload identity federation profile、ant CLI 登录导出 profile、或 Admin API key 环境变量，且 profile 优先于 API key/token。要求 Terraform 1.0+（write-only secrets 需 1.11+），examples 目录提供完整配置；当前为公开 beta，可能出现破坏性变更。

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

- 以 HCL 配置管理 Anthropic 组织与 Claude Managed Agents 资源
- 三种凭据方式：workload identity federation、ant CLI profile、Admin API key
- 从 Terraform Registry 安装，examples 目录含完整配置示例

## 适用场景

- 用 Terraform 管理团队 Anthropic 组织资源
- 在 CI/CD 流水线中以代码方式配置 Claude 托管 Agent
- 统一审查基础设施配置变更历史

## 场景标签

 · 领域:开发运维/基础设施即代码

## 证据(README 行号)

> L10: The Anthropic Terraform provider manages your Anthropic organization and your Claude Managed Agents resources as co
> L19: `terraform init` installs the provider from the Terraform Registry for any configuration that uses `source = "anthr

## 星数曲线

```mermaid
xychart-beta
    title "anthropics/terraform-provider-anthropic 星数(近 18 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 28 --> 91
    line [33, 52, 57, 60, 66, 68, 69, 71, 72, 74, 76, 77, 79, 80, 82, 84, 86, 86]
```

2026-12-05 33 → 2027-01-02 86（+53）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `c1ef44131e5b` · [字段定义](../../DATASET.md)*
