# anthropics/terraform-provider-anthropic

⭐ 79 · Go · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/anthropics/terraform-provider-anthropic) · 组织维护

**以代码方式管理 Anthropic 组织与 Claude 托管 Agent 资源的 Terraform 提供商**

Anthropic 官方的 Terraform provider，用于将 Anthropic 组织与 Claude Managed Agents 资源以声明式配置管理。通过 terraform init 从 Terraform Registry 安装，凭据支持 workload identity federation、ant CLI 登录或 ANTHROPIC_API_KEY 三种方式；要求 Terraform 1.0+（写只读密钥需 1.11+）。当前为公开 beta，README 提示可能存在破坏性变更，采用 Apache 2.0 许可（个别文件除外）。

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
- 通过 Terraform Registry 安装，官方源地址为 anthropics/anthropic
- 支持三种凭据方式：identity federation、ant CLI profile、API key
- examples 目录提供完整配置示例

## 适用场景

- 将 Anthropic 组织资源纳入基础设施即代码流程
- 在 CI/CD 流水线中以托管凭据管理 Claude Agent 资源
- 团队统一维护 Terraform 配置管理 Anthropic 资源

## 场景标签

 · 领域:开发运维/基础设施即代码

## 证据(README 行号)

> L10: The Anthropic Terraform provider manages your Anthropic organization and your Claude Managed Agents resources as co
> L19: `terraform init` installs the provider from the Terraform Registry for any configuration that uses `source = "anthr

## 星数曲线

```mermaid
xychart-beta
    title "anthropics/terraform-provider-anthropic 星数(近 14 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 29 --> 83
    line [33, 52, 57, 60, 66, 68, 69, 71, 72, 74, 76, 77, 79, 79]
```

2026-12-05 33 → 2026-12-23 79（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `9825252212f9` · [字段定义](../../DATASET.md)*
