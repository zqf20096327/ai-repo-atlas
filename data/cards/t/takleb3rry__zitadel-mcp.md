# takleb3rry/zitadel-mcp

⭐ 13 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/takleb3rry/zitadel-mcp) · 个人维护

**让 AI 工具经 MCP 管理 Zitadel 身份与权限**

一个 MCP 服务器，将 Zitadel 身份管理操作暴露为 39 个工具，覆盖用户、项目、OIDC 应用、角色授权、组织管理员、服务账户、登录策略与登录/通知文本的管理。工具由 Claude Code 等 MCP 客户端经自然语言调用。内置 RBAC 两角色模型（admin/standard）、无 Super Admin 模式、v2 授权 API 及 v1 回退；敏感输出（client secret、私钥）写入文件而非返回对话，PII 从调试日志脱敏。需 TypeScript 构建，经 git clone 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 39 个 MCP 工具覆盖用户/项目/应用/角色/服务账户管理
- 原子化用户开通工具（创建+授权+管理员授予，幂等）
- 私钥与 client secret 不进入 AI 对话，写入文件并脱敏日志
- 支持 v2 AuthorizationService 并自动回退 v1 user-grants

## 适用场景

- 通过 Claude Code 用自然语言开通和停用 Zitadel 用户
- 为应用创建 OIDC 应用并管理角色授权
- 批量管理组织管理员授予并保护最后一名 ORG_OWNER

## 场景标签

`工作流自动化` `网络安全` · 领域:效率与自动化

## 证据(README 行号)

> L3: An MCP (Model Context Protocol) server for Zitadel identity management. Manage users, projects, applications, roles,
> L8: ## Tools (39)
> L96: ```bash

## 星数曲线

```mermaid
xychart-beta
    title "takleb3rry/zitadel-mcp 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-03 13 → 2027-01-01 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `3eaee9180052` · [字段定义](../../DATASET.md)*
