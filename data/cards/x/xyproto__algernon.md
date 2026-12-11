# xyproto/algernon

⭐ 3,031 · JavaScript · BSD-3-Clause · 推送 2026-12-09 · [GitHub](https://github.com/xyproto/algernon) · [官网](https://algernon.roboticoverlords.org) · 个人维护

**给开发者的单文件 Web 服务器：零配置支持 Lua/Markdown/React 等多栈**

以单个可执行文件分发的纯 Go Web 服务器：内置 HTTP/2 与 HTTP/3(QUIC)、Lua/Teal 脚本处理、Markdown/Pongo2/Amber/Sass/JSX/TypeScript 渲染、npm-less React 19 打包（esbuild），以及 BoltDB（内置）/Redis/PostgreSQL/SQLite/MariaDB/MySQL/MSSQL 数据后端。带用户权限系统、限流、插件（JSON-RPC）、自动刷新预览与 REPL。可经 go install、系统包管理器、预编译发布或 Docker 镜像（<17MB）获取；auto-refresh 仅限 Linux/macOS。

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

- 单可执行文件，无外部依赖，支持 Linux/macOS/64-bit Windows 与 Raspberry Pi 等平台
- 内置 index.prompt 文件机制：指定 content-type 与 Ollama 模型生成内容
- 支持 HTTP/2、HTTP/3(QUIC)、IPv6、限流、插件与多线程缓存
- 支持 BoltDB 内置数据库，无 Redis 时自动回退

## 适用场景

- 用 Lua/Teal 编写服务端逻辑的轻量网站
- 本地预览 Markdown、React JSX/TSX 页面并自动刷新
- 无需先部署数据库主机即可启动的应用（内置 Bolt）
- 通过 index.prompt 让网页调用本地 LLM 生成内容

## 场景标签

 · 领域:Web 基础设施/服务器

## 证据(README 行号)

> L9: Web server with built-in support for HTTP/2, HTTP/3 (QUIC), Lua, Teal, Markdown, Pongo2, HyperApp, Amber, Sass(SCSS)
> L73:  * index.prompt is a content-type, an Ollama model, a blank line and a prompt, for generating content with LLMs.
> L91: * The server can be configured by command line flags or with a lua script, but no configuration should be needed fo

## 星数曲线

```mermaid
xychart-beta
    title "xyproto/algernon 星数(近 11 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-15", "2026-11-20", "2026-11-29", "2026-11-30", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 3026 --> 3033
    line [3032, 3031, 3030, 3028, 3027, 3028, 3029, 3030, 3029, 3031, 3031]
```

2026-11-12 3,032 → 2026-12-11 3,031（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `3d8ab9a3fbc3` · [字段定义](../../DATASET.md)*
