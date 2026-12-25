# 7tg/django-admin-mcp

⭐ 36 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/7tg/django-admin-mcp) · [官网](https://7tg.github.io/django-admin-mcp/) · 个人维护

**让 AI 助手通过 MCP 安全操作 Django admin 的后端组件**

一个 Django app：向 ModelAdmin 添加 mixin 后，自动为模型生成 MCP 工具（分页读取、单条/批量写、admin action 执行、关系遍历、历史查看等），供 Claude Code 等 MCP 客户端调用。每次调用都经过 Django admin 的权限校验、full_clean 验证与 LogEntry 审计；按用户发放令牌，支持字段级暴露范围、令牌过期与撤销、敏感值脱敏。依赖仅 Django 与 Pydantic，pip 安装。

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

- 一个 mixin 将 ModelAdmin 自动生成为 MCP 工具（CRUD、bulk、actions、related、history）
- 所有调用走 Django admin 权限与审计（LogEntry 记录在令牌所属用户下）
- 令牌体系：哈希存储、权限与组交叉、可配置过期与撤销
- mcp_fields/mcp_exclude_fields 限制字段暴露，get_queryset 限制行范围

## 适用场景

- 让 Claude 等 AI 助手在权限受控下对后台数据做增删改查
- 让 agent 执行已注册的 admin action（如发布、导出 CSV）
- 为后台数据操作保留完整审计记录的场景

## 场景标签

 · 领域:开发者工具/LLM 基础设施

## 证据(README 行号)

> L14: Add a mixin to your `ModelAdmin` and MCP clients get CRUD, admin actions and relationship traversal, inside Django'
> L32: A generic Django MCP server or a hand-rolled FastMCP wrapper asks you to define tools, schemas and permission check
> L97: Plus `find_models` to discover everything exposed, MCP prompts for common workflows, and read-only resources at `mo

## 星数曲线

```mermaid
xychart-beta
    title "7tg/django-admin-mcp 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-12-13", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 32 --> 37
    line [33, 34, 35, 36, 36]
```

2026-11-26 33 → 2026-12-25 36（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `0166b56a3349` · [字段定义](../../DATASET.md)*
