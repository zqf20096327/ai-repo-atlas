# mob3net/mob3

⭐ 64 · Go · AGPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/mob3net/mob3) · [官网](https://mob3.net) · 个人维护

**给 Vim 用户与 AI agent 用的终端网页浏览器**

Go 编写的终端网页浏览器，内置 HTML 渲染引擎、JavaScript 运行时、ANSI 渲染与内联图片支持，结合 Vim 风格按键、鼠标控制与浏览器式导航。可通过 -mcp 以无头模式运行 Model Context Protocol 服务器（stdio），提供 navigate/snapshot/links/form/click/screenshot 等 30 余个工具供脚本与 AI agent 驱动浏览。定位为内容浏览器，对重 JavaScript 应用支持受限，无音视频播放；以静态二进制发布，支持 Linux/macOS，Windows 需 WSL。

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
- -mcp 无头模式提供 30 余个 MCP 工具供 agent 操控网页
- Vim 风格交互、主题系统与单文件 profile（历史/cookie/书签）
- 静态二进制发布，覆盖 Linux/macOS 多架构

## 适用场景

- 在终端里用 Vim 按键浏览文字型网页
- 让 AI agent 通过 MCP 无头浏览、读取页面与填表单
- 脚本化截图或转储网页内容

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: MOB3 is a lightweight terminal web browser with a built-in HTML rendering engine, JavaScript runtime, ANSI renderer 
> L97: `mob3 -mcp` runs a headless browser as a Model Context Protocol server over stdin/stdout. It accepts an optional st
> L106: MOB3 MCP is a compact, text-first browser over stdio for agents: navigate, read paged page text, inspect links and

## 星数曲线

```mermaid
xychart-beta
    title "mob3net/mob3 星数(近 13 点)"
    x-axis ["2026-11-19", "2026-11-26", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18"]
    y-axis "stars" 2 --> 69
    line [7, 8, 9, 11, 22, 43, 51, 56, 58, 62, 63, 64, 64]
```

2026-11-19 7 → 2026-12-18 64（+57）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `cf35ab23d2ff` · [字段定义](../../DATASET.md)*
