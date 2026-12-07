# cboxdk/statamic-mcp

⭐ 42 · PHP · MIT · 推送 2026-12-05 · [GitHub](https://github.com/cboxdk/statamic-mcp) · [官网](https://cbox.dk/packages/statamic-mcp) · 个人维护

**让 AI 助手结构化操作 Statamic CMS 内容的 MCP 服务器**

基于 Laravel MCP 的 Statamic CMS v6 MCP 服务器，通过基于路由器的架构把蓝图、条目、分类、全局、结构、资产、用户、表单与系统管理等能力组织为带 -read/-write/-admin 工具分面的域路由器，供 Claude、Cursor 等客户端调用。提供作用域令牌、OAuth 2.1 + PKCE、限速、审计日志与路径遍历防护等安全机制；Web 端点默认关闭，需显式启用。依赖 PHP 8.3+、Laravel 12+ 与 Statamic 6.44+，通过 Composer 作为 Statamic 插件安装。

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

- 域路由器架构：read 与 write/admin 工具分面分离
- 作用域令牌、OAuth 2.1/PKCE、限速与审计日志
- statamic-discover 按意图发现授权工具与输入输出 schema
- 支持第三方包通过 BaseRouter 集成注册自定义工具

## 适用场景

- 让 AI 助手代为创建、发布与翻译 CMS 条目
- 用自然语言查询蓝图并生成 TypeScript 类型
- 对站点存量内容做审计、校验与交叉引用分析
- 通过 AI 清理缓存并查看系统状态

## 场景标签

 · 领域:开发者工具/内容管理

## 证据(README 行号)

> L3: A comprehensive MCP (Model Context Protocol) server for Statamic CMS v6 that provides AI assistants with structured 
> L56: The MCP server organizes capabilities into domain routers. Clients see separate
> L130: ### Router-Based Design

## 星数曲线

```mermaid
xychart-beta
    title "cboxdk/statamic-mcp 星数(近 5 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-30", "2026-12-04", "2026-12-07"]
    y-axis "stars" 37 --> 43
    line [38, 40, 41, 42, 42]
```

2026-11-07 38 → 2026-12-07 42（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `374149aeabe5` · [字段定义](../../DATASET.md)*
