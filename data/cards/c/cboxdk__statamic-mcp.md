# cboxdk/statamic-mcp

⭐ 43 · PHP · MIT · 推送 2026-12-16 · [GitHub](https://github.com/cboxdk/statamic-mcp) · [官网](https://cbox.dk/packages/statamic-mcp) · 个人维护

**为 AI 助手提供 Statamic CMS v6 结构化访问的 MCP 服务器**

基于路由架构的 Model Context Protocol 服务器，将 Statamic CMS v6 的内容管理能力以 MCP 工具形式暴露给 AI 助手：覆盖蓝图、条目、分类词、全局、结构、资产、用户、表单与系统管理等域，读写/管理工具分面分离，配合作用域令牌、OAuth 2.1、速率限制与审计日志。经 Composer 安装为 Statamic 插件，默认仅 stdio，Web 端点需显式启用；要求 PHP 8.3+、Laravel 12+、Statamic 6.44.3+ 与 Laravel MCP。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按域组织的路由式 MCP 工具（蓝图/条目/资产/用户/表单/系统等）
- 读写与管理工具分面分离，工具目录按调用方权限过滤
- 作用域令牌、OAuth 2.1（PKCE）、速率限制与审计日志
- 支持第三方包通过 BaseRouter 集成自有工具

## 适用场景

- 让 Cursor/Claude 等客户端通过 MCP 直接管理 Statamic 内容
- 用自然语言创建条目、生成字段类型或校验内容
- 对站点内容做只读审计与交叉引用分析

## 场景标签

 · 领域:开发者工具/内容管理

## 证据(README 行号)

> L3: A comprehensive MCP (Model Context Protocol) server for Statamic CMS v6 that provides AI assistants with structured 
> L56: The MCP server organizes capabilities into domain routers. Clients see separate

## 星数曲线

```mermaid
xychart-beta
    title "cboxdk/statamic-mcp 星数(近 5 点)"
    x-axis ["2026-11-21", "2026-11-30", "2026-12-04", "2026-12-18", "2026-12-20"]
    y-axis "stars" 39 --> 44
    line [40, 41, 42, 43, 43]
```

2026-11-21 40 → 2026-12-20 43（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `a6d55a175e63` · [字段定义](../../DATASET.md)*
