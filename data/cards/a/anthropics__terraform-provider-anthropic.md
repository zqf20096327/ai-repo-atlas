# anthropics/terraform-provider-anthropic

⭐ 72 · Go · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/anthropics/terraform-provider-anthropic) · 组织维护

**以代码方式管理 Anthropic 组织与 Claude Managed Agents 资源的 Terraform Provider**

Anthropic 官方发布的 Terraform Provider（公开 beta），用于将 Anthropic 组织及 Claude Managed Agents 资源以基础设施即代码方式管理。通过 terraform init 从 Terraform Registry 安装，源地址为 anthropics/anthropic；运行需设置 ANTHROPIC_API_KEY（Admin API key），要求 Terraform 1.0+（写只读密钥需 1.11+）。examples 目录提供完整配置示例，文档在 platform.claude.com 与 Terraform Registry。项目处于 beta 阶段，README 提示后续可能存在破坏性变更。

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
- 通过 Terraform Registry 分发（terraform init 自动安装）
- examples 目录提供完整配置示例
- 支持 write-only secrets（需 Terraform 1.11+）

## 适用场景

- 用 Terraform 管理团队的 Anthropic 组织资源配置
- 将 Claude Managed Agents 纳入基础设施即代码流程
- 对组织资源变更做版本化与代码审查

## 场景标签

 · 领域:开发运维/基础设施即代码

## 证据(README 行号)

> L10: The Anthropic Terraform provider manages your Anthropic organization and your Claude Managed Agents resources as co
> L19: `terraform init` installs the provider from the Terraform Registry for any configuration that uses `source = "anthr

## 星数曲线

```mermaid
xychart-beta
    title "anthropics/terraform-provider-anthropic 星数(近 9 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-17"]
    y-axis "stars" 30 --> 74
    line [33, 52, 57, 60, 66, 68, 69, 71, 71]
```

2026-12-05 33 → 2026-12-17 71（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `9f5d2b21f383` · [字段定义](../../DATASET.md)*
