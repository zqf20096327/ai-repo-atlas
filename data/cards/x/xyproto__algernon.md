# xyproto/algernon

⭐ 3,030 · JavaScript · BSD-3-Clause · 推送 2026-12-06 · [GitHub](https://github.com/xyproto/algernon) · [官网](https://algernon.roboticoverlords.org) · 个人维护

**给开发者的单文件多后端 Web 服务器，支持 Lua 脚本与 LLM 生成**

纯 Go 编写的自包含 Web 服务器，单个可执行文件内置 HTTP/2、HTTP/3 (QUIC)、Lua/Teal 脚本处理、Markdown/Pongo2/Amber/Sass/JSX/TypeScript 渲染，以及 BoltDB/Redis/Valkey/PostgreSQL/SQLite/MariaDB/MySQL/MSSQL 多种数据库后端。支持用户与权限管理、限流、插件（JSON-RPC）、自动刷新预览、交互式 REPL。通过 index.prompt 文件接入 Ollama 模型按提示生成内容。支持 Linux、macOS 与 64 位 Windows，默认 Redis 后端、无 Redis 时回退内置 Bolt。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单个可执行文件，无外部依赖，支持 HTTP/2 与 HTTP/3 (QUIC)
- index.lua/index.md 等 15 种特殊文件名约定直接作为页面或处理器
- index.prompt 文件接入 Ollama 模型生成内容
- 多数据库后端：Redis/PostgreSQL/MySQL/MSSQL/SQLite/内置 BoltDB

## 适用场景

- 用 Lua 脚本快速搭建带数据后端的动态网站
- 本地预览 Markdown/JSX/TSX 页面并自动刷新
- 通过 prompt 文件让页面内容由 Ollama 模型生成
- 在树莓派等小平台上运行自包含 Web 服务

## 场景标签

 · 领域:Web 开发/服务器软件

## 证据(README 行号)

> L9: Web server with built-in support for HTTP/2, HTTP/3 (QUIC), Lua, Teal, Markdown, Pongo2, HyperApp, Amber, Sass(SCSS)
> L73:  * index.prompt is a content-type, an Ollama model, a blank line and a prompt, for generating content with LLMs.

## 星数曲线

```mermaid
xychart-beta
    title "xyproto/algernon 星数(近 10 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-13", "2026-11-15", "2026-11-20", "2026-11-29", "2026-11-30", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 3026 --> 3033
    line [3031, 3032, 3031, 3030, 3028, 3027, 3028, 3029, 3030, 3030]
```

2026-11-07 3,031 → 2026-12-07 3,030（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `7c4bc4a9c034` · [字段定义](../../DATASET.md)*
