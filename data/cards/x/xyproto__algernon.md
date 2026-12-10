# xyproto/algernon

⭐ 3,031 · JavaScript · BSD-3-Clause · 推送 2026-12-09 · [GitHub](https://github.com/xyproto/algernon) · [官网](https://algernon.roboticoverlords.org) · 个人维护

**给开发者的免配置一体化 Go Web 服务器，含 LLM 页面生成**

用 Go 编写的单可执行文件 Web 服务器，默认无需配置即可启动：支持 HTTP/2 与 HTTP/3(QUIC)、以 Lua/Teal 作为请求处理器，内置 Markdown、Pongo2、Amber、Sass、GCSS、JSX/TSX 等文件类型的即时渲染，数据库后端可选 Redis、内置 BoltDB、PostgreSQL、SQLite、MariaDB/MySQL、MSSQL、Valkey。特殊文件 index.prompt 可指定 Ollama 模型与提示词生成内容。带自动刷新预览、REPL、插件、用户权限与限速；Go 1.26+ 编译，亦提供多平台预编译包与 Docker 镜像。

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

- 单文件自包含、免配置即可启动，内置 Lua 解释器与 BoltDB
- index.prompt 文件通过 Ollama 模型生成页面内容
- 支持 HTTP/2/HTTP/3(QUIC)、IPv6、限速、插件与用户权限
- 自动刷新实时预览（Server Sent Events）

## 适用场景

- 本地快速预览 Markdown 或前端页面
- 用 Lua 脚本快速搭建小型 Web 服务与 API 处理器
- 免搭建数据库环境的一体化 Web 应用部署
- 通过 index.prompt 结合 Ollama 生成页面内容

## 场景标签

 · 领域:Web 开发/服务器

## 证据(README 行号)

> L9: Web server with built-in support for HTTP/2, HTTP/3 (QUIC), Lua, Teal, Markdown, Pongo2, HyperApp, Amber, Sass(SCSS)
> L73:  * index.prompt is a content-type, an Ollama model, a blank line and a prompt, for generating content with LLMs.
> L54: Written in Go. Uses Bolt (built-in), MySQL, PostgreSQL, SQLite or Valkey/Redis (recommended) for the database backe

## 星数曲线

```mermaid
xychart-beta
    title "xyproto/algernon 星数(近 10 点)"
    x-axis ["2026-11-11", "2026-11-13", "2026-11-15", "2026-11-20", "2026-11-29", "2026-11-30", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10"]
    y-axis "stars" 3026 --> 3033
    line [3032, 3031, 3030, 3028, 3027, 3028, 3029, 3030, 3029, 3031]
```

2026-11-11 3,032 → 2026-12-10 3,031（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `d8d8d8a5b59f` · [字段定义](../../DATASET.md)*
