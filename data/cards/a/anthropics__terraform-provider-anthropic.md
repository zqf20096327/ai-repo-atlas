# anthropics/terraform-provider-anthropic

⭐ 74 · Go · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/anthropics/terraform-provider-anthropic) · 组织维护

**用 Terraform 以代码方式管理 Anthropic 组织与 Claude 资源**

Anthropic 官方 Terraform provider，处于公开 beta 阶段，用于将 Anthropic 组织与 Claude Managed Agents 资源以基础设施即代码方式管理。通过 Terraform Registry 分发，配置中指定 source = "anthropics/anthropic" 后由 terraform init 安装；使用时需设置 ANTHROPIC_API_KEY（Admin API key），examples 目录提供完整配置示例。要求 Terraform 1.0 及以上（write-only secrets 需 1.11+）。README 提示 beta 期间可能存在破坏性变更。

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

- 通过 Terraform Registry 分发，terraform init 自动安装
- 以代码方式管理 Anthropic 组织与 Claude Managed Agents 资源
- examples 目录提供完整配置示例
- 要求 Terraform 1.0+，write-only secrets 需 1.11+

## 适用场景

- 用 Terraform 声明式管理 Anthropic 组织资源
- 在 IaC 流水线中纳入 Claude 资源的配置与变更
- 团队统一管理 Claude Managed Agents 的配置

## 场景标签

 · 领域:开发工具/基础设施即代码

## 证据(README 行号)

> L10: The Anthropic Terraform provider manages your Anthropic organization and your Claude Managed Agents resources as co
> L19: `terraform init` installs the provider from the Terraform Registry for any configuration that uses `source = "anthr

## 星数曲线

```mermaid
xychart-beta
    title "anthropics/terraform-provider-anthropic 星数(近 10 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19"]
    y-axis "stars" 29 --> 78
    line [33, 52, 57, 60, 66, 68, 69, 71, 72, 74]
```

2026-12-05 33 → 2026-12-19 74（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `e9e2f52e9234` · [字段定义](../../DATASET.md)*
