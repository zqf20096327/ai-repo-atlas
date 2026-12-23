# xyproto/algernon

⭐ 3,032 · JavaScript · BSD-3-Clause · 推送 2026-12-22 · [GitHub](https://github.com/xyproto/algernon) · [官网](https://algernon.roboticoverlords.org) · 个人维护

**给开发者的单二进制 Go Web 服务器，内置 Lua 与多数据库**

以单个可执行文件分发的纯 Go Web 服务器：默认 HTTPS+HTTP/2，可开 QUIC（HTTP/3），页面可用 Markdown、Pongo2、Amber、JSX/TSX、Teal/Lua 编写，内置 esbuild 转译 JSX/TSX 而无需 npm；数据后端可选 BoltDB（内置）、Redis、Valkey、PostgreSQL、SQLite、MariaDB/MySQL、MSSQL。带用户权限系统、限流、插件（JSON-RPC）、自动刷新预览与交互式 REPL。无需配置即可启动，安装方式覆盖 Homebrew、pacman、go install 与 Docker。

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

- 单文件自包含可执行文件，无外部依赖（纯 Go）
- 内置 Lua 解释器，index.lua 可作为 HTTP handler
- 支持 BoltDB/Redis/Valkey/PostgreSQL/SQLite/MariaDB/MySQL/MSSQL 多后端
- 支持 index.prompt 文件调用 Ollama 模型生成内容

## 适用场景

- 零配置本地起一个支持 Lua 脚本的 Web 服务
- 用 Markdown/Sass 快速预览和开发静态页面
- 在树莓派等小平台上部署单二进制 Web 服务器
- 通过 index.prompt 在页面中调用本地 LLM 生成内容

## 场景标签

 · 领域:Web 服务器/开发工具

## 证据(README 行号)

> L9: Web server with built-in support for HTTP/2, HTTP/3 (QUIC), Lua, Teal, Markdown, Pongo2, HyperApp, Amber, Sass(SCSS)
> L73:  * index.prompt is a content-type, an Ollama model, a blank line and a prompt, for generating content with LLMs.
> L122: * No external dependencies, only pure Go.

## 星数曲线

```mermaid
xychart-beta
    title "xyproto/algernon 星数(近 9 点)"
    x-axis ["2026-11-24", "2026-11-29", "2026-11-30", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-22", "2026-12-23"]
    y-axis "stars" 3026 --> 3033
    line [3028, 3027, 3028, 3029, 3030, 3029, 3031, 3032, 3032]
```

2026-11-24 3,028 → 2026-12-23 3,032（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `662d16f309f0` · [字段定义](../../DATASET.md)*
