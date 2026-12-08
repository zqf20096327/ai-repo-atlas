# t8y2/dbx

⭐ 32,528 · Rust · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/t8y2/dbx) · [官网](https://dbxio.com) · 个人维护 · 中文 README

**轻量跨平台数据库客户端：管理 100+ 数据库并内置 AI 助手**

用 Rust 构建的数据库管理工具，单一二进制约 25 MB，不捆绑 Java/Python/Chromium。支持 100+ 数据库连接，提供查询编辑器、数据网格、Schema 工具、数据导入导出与 Redis/MongoDB 专用浏览器，并覆盖 Kafka 等消息队列与中间件控制台。AI 部分包括自然语言生成 SQL、SQL 解释/优化/纠错及生成 SQL 的安全检查，通过 MCP Server 让 AI 编码代理用已配置连接查询数据库；分发形态含 macOS/Windows/Linux 桌面端、Docker/Web、npm CLI 与预编译 MCP 二进制。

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

- 单一 Rust 二进制约 25 MB，支持 100+ 数据库与国产数据库（达梦、人大金仓等）
- AI SQL 助手：自然语言生成 SQL、解释/优化/纠错，运行前安全检查
- 独立 MCP Server 让 Claude Code/Cursor 等 AI 代理查询数据库，含连接白名单与三级权限模式
- 签名沙箱插件系统，Go/TypeScript SDK 可自建插件

## 适用场景

- 用一个工具管理 MySQL、Redis、MongoDB 等多种数据库
- 让 AI 编码代理通过 MCP 直接查询已有数据库连接
- 用自然语言生成并检查 SQL 后执行
- Docker 自托管为团队提供 Web 访问入口

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L104:  🪶 25 MB, zero runtime bloat
> L111:  DBX speaks the Model Context Protocol. Claude Code, Cursor, Windsurf, and other AI coding agents can query your d
> L134: Describe what you want in plain language — get SQL back. DBX can explain queries, optimize SQL, fix errors, and ru

## 星数曲线

```mermaid
xychart-beta
    title "t8y2/dbx 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 29265 --> 32824
    line [29561, 29912, 30046, 30181, 30305, 30339, 30381, 30519, 30629, 30775, 30924, 31055, 31099, 31141, 31226, 31428, 31537, 31711, 31766, 31834, 31980, 32189, 32326, 32434, 32482, 32528, 32528]
```

2026-11-08 29,561 → 2026-12-08 32,528（+2,967）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `587c161aa30d` · [字段定义](../../DATASET.md)*
