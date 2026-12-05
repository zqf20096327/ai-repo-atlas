# xyproto/algernon

⭐ 3,029 · JavaScript · BSD-3-Clause · 推送 2026-12-04 · [GitHub](https://github.com/xyproto/algernon) · [官网](https://algernon.roboticoverlords.org) · 个人维护

**给开发者的自包含单文件 Go Web 服务器，内置 Lua/多数据库/Ollama 支持**

以 Go 编写的单体可执行 Web 服务器，默认零配置启动；支持 HTTP/2 与 HTTP/3(QUIC)、Lua/Teal 脚本处理请求、Markdown/Pongo2/Amber/JSX/TSX 等文件按扩展名即时渲染，数据库后端可选 Redis/Valkey、内置 BoltDB、PostgreSQL、SQLite、MariaDB/MySQL、MSSQL。带用户权限系统、限流、插件（JSON-RPC over stdio）、自动刷新预览与 REPL。LLM 方面：index.prompt 文件可指定模型与提示词，通过内置 Ollama 支持生成内容。源码编译需 Go 1.26+。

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

- 单文件自包含可执行，纯 Go 无外部依赖
- index.prompt 文件指定 Ollama 模型与提示词生成内容
- 多数据库后端：Redis/Valkey、内置 BoltDB、PostgreSQL、SQLite、MySQL/MariaDB、MSSQL
- Lua/Teal 作为请求 handler，JSX/TSX 内置转译，npm-less React 19

## 适用场景

- 零配置本地起一个支持 Markdown/JSX 即时渲染的小型网站
- 用 Lua 脚本写后端 handler 并配合 Redis 或 Bolt 存数据
- 通过 .prompt 文件在网页中调用本地 Ollama 生成内容
- 在树莓派等小平台上跑自包含 Web 服务

## 场景标签

 · 领域:Web 服务器/后端工具

## 证据(README 行号)

> L9: Web server with built-in support for HTTP/2, HTTP/3 (QUIC), Lua, Teal, Markdown, Pongo2, HyperApp, Amber, Sass(SCSS)
> L73:  * index.prompt is a content-type, an Ollama model, a blank line and a prompt, for generating content with LLMs.
> L172: The idea is that web pages can be written in Markdown, Pongo2, Amber, HTML or JSX (+React or HyperApp), depending 

## 星数曲线

```mermaid
xychart-beta
    title "xyproto/algernon 星数(近 9 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-13", "2026-11-15", "2026-11-20", "2026-11-29", "2026-11-30", "2026-12-05"]
    y-axis "stars" 3026 --> 3033
    line [3032, 3031, 3032, 3031, 3030, 3028, 3027, 3028, 3029]
```

2026-11-02 3,032 → 2026-12-05 3,029（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `458629e4f21f` · [字段定义](../../DATASET.md)*
