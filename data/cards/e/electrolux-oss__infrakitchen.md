# electrolux-oss/infrakitchen

⭐ 139 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/electrolux-oss/infrakitchen) · [官网](https://opensource.electrolux.one/infrakitchen) · 组织维护

**面向平台工程的基础设施管理开发平台，支持 AI agent 经 MCP 管理**

InfraKitchen 是一个开源开发者平台，将平台工程实践引入基础设施管理：平台团队从 Git 导入 OpenTofu/Terraform 模块并发布为版本化模板（golden path），开发者经 Web 界面自助创建资源，内置审批流、角色权限与审计日志。平台执行代码到云账户并记录变更，提供漂移检测、成本（FinOps）视图、GraphQL API、定时执行与可扩展 worker。支持自托管，代码与状态保留在用户自己的 Git 仓库和存储中。AI agents 通过 MCP 服务器在用户权限范围内管理基础设施。本地运行需 Nix 或 Podman 及 git。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 平台团队发布 OpenTofu/Terraform 版本化模板，开发者 Web 界面自助创建资源
- 内置审批门、角色权限、审计日志与漂移检测
- AI agents 通过 MCP 服务器在用户权限内管理基础设施
- 集成 GitHub/GitLab/Bitbucket/Azure DevOps 及 AWS/Azure/GCP 等云

## 适用场景

- 平台团队向开发者提供自助式基础设施服务并保持标准
- 用统一模板和审批流替代工单式基础设施申请
- 自托管替代托管 Terraform 服务并导入已有基础设施

## 场景标签

 · 领域:开发运维/基础设施管理

## 证据(README 行号)

> L11: InfraKitchen is an open source Developer Platform that brings Platform Engineering practices to infrastructure mana
> L42: ||**AI agents**|AI agents manage infrastructure through an MCP server, within the user's permissions|
> L48: 1. Follow the Quick Start to run InfraKitchen locally and provision your first resource in about 10 minutes. You ne

## 星数曲线

```mermaid
xychart-beta
    title "electrolux-oss/infrakitchen 星数(近 7 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-12-06", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-22"]
    y-axis "stars" 133 --> 140
    line [134, 135, 134, 135, 138, 139, 139]
```

2026-11-23 134 → 2026-12-22 139（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `5b520d0b4f3b` · [字段定义](../../DATASET.md)*
