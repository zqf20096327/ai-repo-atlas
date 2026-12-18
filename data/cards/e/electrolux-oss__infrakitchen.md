# electrolux-oss/infrakitchen

⭐ 139 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/electrolux-oss/infrakitchen) · [官网](https://opensource.electrolux.one/infrakitchen) · 组织维护

**让平台团队发布模板、开发者自助开通云资源的平台**

面向基础设施管理的开源开发者平台：平台团队从 Git 导入 OpenTofu/Terraform 模块并发布为版本化模板，开发者经 Web 界面自助填写变量创建资源，无需 CLI 或直接云访问。内置审批流、基于角色的权限、审计日志、漂移检测、GraphQL API 与定时执行，状态保存在用户自己的 S3/Azure/GCS/PostgreSQL。可自托管，凭据与数据留在用户环境。运行需 Nix 或 Podman 与 git。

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

- 平台团队发布 OpenTofu/Terraform 模板，开发者 Web 自助开通资源
- 审批流、RBAC、审计日志与漂移检测
- 集成 GitHub/GitLab/Bitbucket/Azure DevOps 与 AWS/Azure/GCP 等云
- AI agent 经 MCP server 在用户权限内管理基础设施

## 适用场景

- 平台团队建立模板化的自助基础设施通道
- 开发者无需深入基础设施知识即可申请云资源
- 从托管 Terraform 服务迁移并保留现有代码与状态

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L11: InfraKitchen is an open source Developer Platform that brings Platform Engineering practices to infrastructure mana
> L41: ||**AI agents**|AI agents manage infrastructure through an MCP server, within the user's permissions|

## 星数曲线

```mermaid
xychart-beta
    title "electrolux-oss/infrakitchen 星数(近 7 点)"
    x-axis ["2026-11-19", "2026-11-26", "2026-12-06", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18"]
    y-axis "stars" 133 --> 140
    line [134, 135, 134, 135, 138, 139, 139]
```

2026-11-19 134 → 2026-12-18 139（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `97bc679138ed` · [字段定义](../../DATASET.md)*
