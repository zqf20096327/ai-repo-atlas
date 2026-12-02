# t8y2/dbx

⭐ 31,980 · Rust · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/t8y2/dbx) · [官网](https://dbxio.com) · 个人维护 · 中文 README

**面向开发者/DBA 的轻量跨平台数据库客户端，内置 AI 助手**

基于 Rust 构建的数据库管理工具，单个约 25 MB 二进制，无需 Java/Python/Chromium 运行时。支持 100+ 数据库连接（含国产数据库），提供查询编辑器、数据网格、模式工具、数据导入导出、消息队列与中间件控制台、签名沙箱插件系统。AI 部分：自然语言生成/解释/优化 SQL 并经安全检查执行；另有独立分发的 MCP Server，供 AI 编码代理通过已配置连接查询数据库，权限分 read_only/safe_write/high_risk_write 三档。提供桌面端、Docker/Web、CLI 多种形态。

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

## 动量与使用信号

- 维护:`active` — 距上次 push 0.7 天,年发版 100,364 位贡献者
- 涨星:近 1 天 **+123**(自 20261016 起算)
- 安装:npm 包 `@dbx-app/mcp-server` 月下载 45,076
- 平台:— · 协议:OPENAI-API / MCP / OLLAMA

## 能力要点

- 100+ 数据库连接，约 25 MB 单二进制，无 JRE/Python/Chromium 依赖
- 内置 AI SQL 助手，支持 Claude/OpenAI/本地模型及 OpenAI 兼容端点，AI 生成 SQL 经安全检查后执行
- 独立 MCP Server 使 Claude Code/Cursor 等 AI 代理查询数据库，含三级权限模式
- 插件系统（S3、Kubernetes、LDAP）带签名校验与沙箱，提供 Go/TypeScript SDK

## 适用场景

- 用一个客户端管理 MySQL、PostgreSQL、Redis、MongoDB 等多种数据库
- 通过自然语言生成、解释和优化 SQL
- 让 AI 编码代理通过 MCP 访问团队已配置的数据库连接
- 自托管 Docker/Web 版供团队共享数据库访问

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L104:  🪶 25 MB, zero runtime bloat
> L107:  🤖 AI that lives in your editor
> L134: Describe what you want in plain language — get SQL back. DBX can explain queries, optimize SQL, fix errors, and ru
> L186: ## AI Agent Integration (MCP)

## 星数曲线

```mermaid
xychart-beta
    title "t8y2/dbx 星数(近 26 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02"]
    y-axis "stars" 27239 --> 32411
    line [28170, 28260, 28357, 28454, 27670, 29561, 29912, 30046, 30181, 30305, 30339, 30381, 30519, 30629, 30775, 30924, 31055, 31099, 31141, 31226, 31428, 31537, 31711, 31766, 31834, 31980]
```

2026-10-30 28,170 → 2026-12-02 31,980（+3,810）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `7282cd2e17f7` · [字段定义](../../DATASET.md)*
