# espocrm/ext-mcp

⭐ 14 · PHP · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/espocrm/ext-mcp) · 组织维护

**让 EspoCRM 成为 MCP 服务器的官方扩展**

EspoCRM 官方发布的 MCP 扩展，安装后使 EspoCRM 实例作为 MCP 服务器运行，供 AI agent 访问 CRM 数据并执行操作。管理员可创建多个 MCP 端点，按端点配置暴露的工具（Find/Read/Create/Update/Delete/Link/Record Stream/Create Post 八类 feature）、字段与过滤器，并可控制端点可连接的用户；工具可见性同时受用户访问权限约束。认证支持 API Key 与 OAuth 2.0（v10.1 起），仅支持 MCP 协议版本 2026-07-28，开发者可通过框架自定义工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 管理员可按端点配置暴露的工具、字段与过滤器
- 工具可见性受用户角色与访问权限控制
- 支持 API Key 与 OAuth 2.0 两种认证方式
- 开发者可通过元数据框架添加自定义工具

## 适用场景

- 让 AI agent 安全地查询和操作公司 CRM 数据
- 为客服团队配置仅含必要工具白名单的 MCP 端点
- 在 CRM 中通过 AI 执行建单、更新、关联记录等操作

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: With the extension installed, EspoCRM can act as an MCP server, allowing AI agents to access CRM data and perform op
> L11: - **Configurable** – Admins can control which tools are exposed to MCP clients and tailor their behavior to their n
> L21: An administrator can create multiple MCP endpoints, each will function as a separate MCP server. For an MCP endpoin

## 星数曲线

```mermaid
xychart-beta
    title "espocrm/ext-mcp 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-03 14 → 2027-01-01 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `dbd11f79e790` · [字段定义](../../DATASET.md)*
