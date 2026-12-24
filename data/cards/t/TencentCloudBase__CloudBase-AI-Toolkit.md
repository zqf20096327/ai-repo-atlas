# TencentCloudBase/CloudBase-AI-Toolkit

⭐ 1,181 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/TencentCloudBase/CloudBase-AI-Toolkit) · [官网](https://docs.cloudbase.net/ai/cloudbase-ai-toolkit/) · 组织维护 · 中文 README

**让 AI 编码工具接入 CloudBase 后端的 MCP/插件工具包**

面向 AI IDE（Cursor、Claude Code 等）的腾讯 CloudBase 集成层：Plugin 一次性安装 MCP Server、Agent Skills 与 Hooks，MCP 在对话中登录、查询/修改数据库、管理云函数与托管并部署，Skills 以场景技能约束代码写法。覆盖 PostgreSQL 与文档数据库、认证存储、函数与 Cloud Run、静态托管与小程序发布。需自备 CloudBase 环境与 Node.js v18.15.0+，支持远程 HTTP/OAuth/静态凭证/本地 npx 四种连接模式，敏感操作需人工确认。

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

- MCP Server 支持登录、数据库 CRUD、云函数与托管部署、日志查看
- Plugin 一步安装 MCP + Skills + Hooks，适配 24+ 款 AI IDE/CLI
- 远程 OAuth 免密钥配置，支持静态凭证用于 CI/CD，本地/自托管云模式可选
- 提供 Supabase 迁移至 CloudBase PostgreSQL 的技能

## 适用场景

- 在对话中让 AI 直接建库、写云函数并部署上线
- 开发 Web 或微信小程序时由 AI 代管数据库与认证
- 从 Supabase 迁移数据到 CloudBase

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: The CloudBase integration layer for AI coding tools: Plugin installs the stack, Skills steer how code is written, MC
> L43: CloudBase is Tencent Cloud’s AI-native all-in-one backend (database, storage, auth, cloud functions, Cloud Run, and
> L47: |**Plugin**|Installs MCP Server, Agent Skills, and Hooks together—less per-IDE wiring|
> L51: This repository ships the npm package `@cloudbase/cloudbase-mcp`, Skills, and AI plugins.

## 星数曲线

```mermaid
xychart-beta
    title "TencentCloudBase/CloudBase-AI-Toolkit 星数(近 16 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1166 --> 1181
    line [1168, 1169, 1167, 1170, 1169, 1170, 1171, 1174, 1176, 1177, 1176, 1177, 1178, 1179, 1180, 1180]
```

2026-11-25 1,168 → 2026-12-24 1,180（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `1419a61de3fb` · [字段定义](../../DATASET.md)*
