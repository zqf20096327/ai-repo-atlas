# geek-fun/sqlkit

⭐ 224 · TypeScript · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/geek-fun/sqlkit) · [官网](https://www.geekfun.club/products/sqlkit/) · 组织维护 · 中文 README

**面向开发者的桌面数据库 GUI 客户端，内置 AI 助手与 MCP 服务**

基于 Rust + Tauri v2 构建的桌面 SQL 客户端，通过原生驱动、PG/MySQL 协议兼容、JDBC 桥接与 HTTP 桥接四种策略连接 70+ 数据库。编辑器基于 Monaco（VS Code 引擎），提供语法高亮、自动补全、多标签、模式浏览、查询历史与结果导出；支持跨引擎数据迁移、SSH 隧道与系统级凭据加密存储。内置 AI 助手支持自然语言生成 SQL、慢查询优化与错误修复，可接入 OpenAI/Anthropic/DeepSeek/Ollama 并自带 key；通过 MCP server 可供 Claude Code、Cursor 等客户端操作数据库。AI、MCP、ER 图等功能属付费订阅，社区版免费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过四种连接策略支持 70+ 数据库（原生 Rust 驱动/协议兼容/JDBC/HTTP 桥接）
- 内置 AI agent：自然语言生成 SQL、执行计划可视化、错误自动修复
- 提供 MCP server（@geek-fun/data-studio-mcp），支持细粒度 AI 权限与 AST 查询分类
- 无遥测、本地凭据加密存储、支持完全离线使用

## 适用场景

- 用一个桌面客户端管理多种数据库的连接、查询与模式浏览
- 在 PostgreSQL、ClickHouse 等不同引擎之间直接迁移数据
- 把本地数据库通过 MCP 接入 Claude Code 或 Cursor 等 AI 编码工具
- 用自然语言让 AI 生成和优化 SQL 查询

## 场景标签

`代码生成` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **An open-source, agentic desktop client for 70+ databases.** Ask in plain language. The built-in agent can inspect 
> L236: Yes — the **Community edition** is free and open source under the Apache 2.0 license. Connections, SQL editing, sc
> L238: Advanced capabilities — AI agent (bring your own LLM), MCP server, ER diagrams, bulk import/export and cross-engin

## 星数曲线

```mermaid
xychart-beta
    title "geek-fun/sqlkit 星数(近 12 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17"]
    y-axis "stars" 215 --> 326
    line [308, 309, 310, 311, 312, 314, 315, 317, 258, 257, 224, 224]
```

2026-11-26 308 → 2026-12-17 224（-84）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `8da6823ef9dc` · [字段定义](../../DATASET.md)*
