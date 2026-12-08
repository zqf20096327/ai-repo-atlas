# mob3net/mob3

⭐ 58 · Go · AGPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/mob3net/mob3) · [官网](https://mob3.net) · 个人维护

**面向 Vim 用户与 AI agent 的终端网页浏览器**

MOB3 是用 Go 编写的终端网页浏览器，内置 HTML 渲染引擎、JavaScript 运行时、ANSI 渲染与内联图片支持，提供 Vim 风格按键、鼠标操作和浏览器式导航。通过 `-mcp` 可启动无头模式，以 Model Context Protocol over stdin/stdout 的形式暴露 navigate、snapshot、form、evaluate 等 30 余个工具，供脚本与 AI agent 无 GUI 控制浏览器。项目定位为内容浏览器，对重 JavaScript 的现代 Web 应用支持有限；提供 GitHub Releases 静态二进制、Docker 镜像与源码构建三种获取方式。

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

- 内置 HTML 渲染引擎与 JavaScript 运行时的终端浏览器
- `mob3 -mcp` 以 stdio MCP server 暴露 30 余个浏览器操作工具
- 静态二进制发布，覆盖 Linux 与 macOS 多架构
- Vim 风格交互、reader 模式、PNG 截图与 profile 管理

## 适用场景

- 在终端中以 Vim 按键习惯浏览文本为主的网页
- 让 AI agent/脚本通过 MCP 无头读取页面文本、操作链接与表单
- 用 `-png` 命令行批量抓取网页截图

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: MOB3 is a lightweight terminal web browser with a built-in HTML rendering engine, JavaScript runtime, ANSI renderer 
> L96: `mob3 -mcp` runs a headless browser as a Model Context Protocol server over stdin/stdout. It accepts an optional st
> L105: MOB3 MCP is a compact, text-first browser over stdio for agents: navigate, read paged page text, inspect links and

## 星数曲线

```mermaid
xychart-beta
    title "mob3net/mob3 星数(近 9 点)"
    x-axis ["2026-11-14", "2026-11-26", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 3 --> 60
    line [7, 8, 9, 11, 22, 43, 51, 56, 56]
```

2026-11-14 7 → 2026-12-08 56（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `c2a949545097` · [字段定义](../../DATASET.md)*
