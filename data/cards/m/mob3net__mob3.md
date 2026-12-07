# mob3net/mob3

⭐ 56 · Go · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/mob3net/mob3) · [官网](https://mob3.net) · 个人维护

**面向 Vim 用户与 AI agent 的终端网页浏览器**

以 Go 编写的终端网页浏览器，内置 HTML 渲染引擎、JavaScript 运行时、ANSI 渲染与内联图片支持，提供 Vim 式按键、鼠标操作与浏览器式导航；定位为内容浏览器，面向文本型页面，不渲染 YouTube 等重 JavaScript 应用。通过 `mob3 -mcp` 以 headless 模式运行 Model Context Protocol 服务器，提供 navigate/snapshot/links/form 等约 30 个工具供脚本与 AI agent 无 GUI 操控网页。提供 Linux/macOS 静态二进制、Docker 镜像与源码构建；配置文件为可选，不启用时不落盘。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 HTML 渲染引擎、JavaScript 运行时与 ANSI/内联图片支持
- `-mcp` 启动 headless MCP 服务器，提供约 30 个页面操控工具
- 单静态二进制，发布覆盖 Linux/macOS 多架构
- 可选加密 profile 文件保存历史/cookie，不启用则不写入磁盘

## 适用场景

- 在终端内以 Vim 按键浏览文本型网页
- 让 Claude Code/Cursor 等 MCP 客户端 headless 操控网页（导航、填表、读文本）
- 脚本中用 -png 截取网页为终端栅格 PNG
- 低资源环境下替代图形浏览器阅读内容

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: MOB3 is a lightweight terminal web browser with a built-in HTML rendering engine, JavaScript runtime, ANSI renderer 
> L96: `mob3 -mcp` runs a headless browser as a Model Context Protocol server over stdin/stdout. It accepts an optional st
> L105: MOB3 MCP is a compact, text-first browser over stdio for agents: navigate, read paged page text, inspect links and

## 星数曲线

```mermaid
xychart-beta
    title "mob3net/mob3 星数(近 8 点)"
    x-axis ["2026-11-14", "2026-11-26", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 3 --> 60
    line [7, 8, 9, 11, 22, 43, 51, 56]
```

2026-11-14 7 → 2026-12-07 56（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `494cd5233666` · [字段定义](../../DATASET.md)*
