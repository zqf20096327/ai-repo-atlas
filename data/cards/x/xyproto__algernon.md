# xyproto/algernon

⭐ 3,033 · JavaScript · BSD-3-Clause · 推送 2026-12-25 · [GitHub](https://github.com/xyproto/algernon) · [官网](https://algernon.roboticoverlords.org) · 个人维护

**给开发者的自包含纯 Go 网页服务器：一个可执行文件覆盖脚本、模板与数据库**

Algernon 是一个用 Go 编写的自包含网页服务器，单个可执行文件内置 Lua/Teal 解释器、多种模板与样式引擎（Pongo2、Amber、Markdown、Sass、GCSS、JSX/TSX）以及数据库后端（内置 BoltDB、Redis、PostgreSQL、SQLite、MariaDB/MySQL、MSSQL）。支持 HTTP/2、HTTP/3 (QUIC)、用户与权限管理、限流、插件（JSON-RPC over stdin/stderr）、热重载与交互式 REPL。特殊文件名（如 index.lua、index.md、index.prompt）自动映射为处理器或渲染页面。需 Go 1.26+ 编译，或使用各平台预编译包与 Docker 镜像。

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

- 单文件自包含：Lua 解释器与 BoltDB 编译进可执行文件，无外部依赖
- 内置 index.prompt 文件机制：指定 Ollama 模型与提示词生成页面内容
- 支持 HTTP/3 (QUIC)、IPv6、限流、插件系统与用户权限管理
- 多数据库后端：BoltDB（内置）、Redis、PostgreSQL、SQLite、MariaDB/MySQL、MSSQL

## 适用场景

- 用 Lua/Teal 快速编写 HTTP 请求处理器并热重载预览
- 本地预览 Markdown README 或文档页面
- 无配置启动小型动态网站，前端页面直接调用 LLM 生成内容
- 在 Raspberry Pi 等 Go 支持的平台运行轻量网页服务

## 场景标签

 · 领域:Web 服务器/开发工具

## 证据(README 行号)

> L9: Web server with built-in support for HTTP/2, HTTP/3 (QUIC), Lua, Teal, Markdown, Pongo2, HyperApp, Amber, Sass(SCSS)
> L73:  * index.prompt is a content-type, an Ollama model, a blank line and a prompt, for generating content with LLMs.
> L137: > I guess the main benefit is that Algernon covers a lot of ground, with a minimum of configuration, while being p

## 星数曲线

```mermaid
xychart-beta
    title "xyproto/algernon 星数(近 10 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-11-30", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-22", "2026-12-25", "2026-12-26"]
    y-axis "stars" 3026 --> 3034
    line [3028, 3027, 3028, 3029, 3030, 3029, 3031, 3032, 3033, 3033]
```

2026-11-27 3,028 → 2026-12-26 3,033（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `cddd5600149e` · [字段定义](../../DATASET.md)*
