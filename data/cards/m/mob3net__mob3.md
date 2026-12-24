# mob3net/mob3

⭐ 65 · Go · AGPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/mob3net/mob3) · [官网](https://mob3.net) · 个人维护

**给 Vim 爱好者与 AI agent 用的终端网页浏览器**

用 Go 编写的终端网页浏览器，内置 HTML 渲染引擎、JavaScript 运行时、ANSI 渲染与内联图片支持，主打 Vim 式按键、鼠标操作与浏览器式导航。除交互浏览外，可经 `mob3 -mcp` 以无头模式作为 Model Context Protocol 服务器运行，提供 30 余个工具（导航、快照、链接/表单检查、Cookie 管理等）供脚本与 AI agent 控制浏览器。定位为内容浏览器，对重 JavaScript 网站支持有限：YouTube 不可用，未登录的 Google 搜索被反爬拦截。静态二进制发布，支持 Linux/macOS。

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

- 内置 HTML 渲染引擎、JavaScript 运行时与内联图片支持的终端浏览器
- Vim 式交互与浏览器式导航（链接提示、find 匹配、阅读模式）
- `-mcp` 无头模式以 MCP 服务器形态提供 30+ 浏览器控制工具
- 静态单二进制，无需 C 依赖，支持 Docker 运行

## 适用场景

- 在终端里以 Vim 按键浏览 Wikipedia 等文本为主的网页
- 让 Claude Code/Cursor 等 MCP 客户端无头控制浏览器抓取与操作页面
- 脚本化网页导航、截图（PNG）与表单填写自动化

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: MOB3 is a lightweight terminal web browser with a built-in HTML rendering engine, JavaScript runtime, ANSI renderer 
> L97: `mob3 -mcp` runs a headless browser as a Model Context Protocol server over stdin/stdout. It accepts an optional st
> L110: The server is local and unauthenticated, and sessions are memory-only by default. `-mcp -profile PATH` can load co

## 星数曲线

```mermaid
xychart-beta
    title "mob3net/mob3 星数(近 14 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-20", "2026-12-24"]
    y-axis "stars" 2 --> 70
    line [7, 8, 9, 11, 22, 43, 51, 56, 58, 62, 63, 64, 65, 65]
```

2026-11-25 7 → 2026-12-24 65（+58）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `43104168faab` · [字段定义](../../DATASET.md)*
