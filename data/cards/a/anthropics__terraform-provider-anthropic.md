# anthropics/terraform-provider-anthropic

⭐ 71 · Go · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/anthropics/terraform-provider-anthropic) · 组织维护

**Anthropic 官方 Terraform Provider：以代码管理 Claude 资源**

Anthropic 官方维护的 Terraform Provider，当前为公开 beta 版，用于以基础设施即代码方式管理 Anthropic 组织和 Claude Managed Agents 资源。通过 Terraform Registry 安装，配置中声明 source = anthropics/anthropic 后运行 terraform init 即可；凭据经 ANTHROPIC_API_KEY 环境变量（Admin API key）提供。要求 Terraform 1.0 及以上（写保密值需 1.11+）。examples 目录含完整配置示例，文档位于 platform.claude.com 与 Terraform Registry。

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
- 经 Terraform Registry 分发，terraform init 自动安装
- 支持通过 ANTHROPIC_API_KEY 环境变量认证
- examples 目录提供完整配置示例

## 适用场景

- 用 Terraform 声明式管理 Anthropic 组织配置
- 在基础设施即代码流程中纳入 Claude Managed Agents 资源
- 团队协作时对 Anthropic 资源做版本化配置管理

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `3954642ae189` · [字段定义](../../DATASET.md)*
