# openclaw/Peekaboo

⭐ 5,657 · Swift · MIT · 推送 2026-12-22 · [GitHub](https://github.com/openclaw/Peekaboo) · [官网](http://www.peekaboo.boo) · 个人维护

**macOS 屏幕捕获与 UI 自动化 CLI，供 AI agent 调用**

提供 macOS 命令行与菜单栏应用，覆盖屏幕截图、辅助功能检查与原生 UI 自动化（点击、输入、滚动、窗口/菜单/ Dock 控制）。内置 agent 可将观察与操作工具组合为自然语言多步任务；也可通过 MCP server 将同一工具集暴露给 Claude Code、Cursor 等 MCP 客户端，多客户端可共享一个进程（HTTP 需 bearer token，仅监听本机）。发布版本要求 macOS 15+，源码构建需 Swift 6.2 与 Node.js 22。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI 覆盖截图、UI 结构化检查（元素 ID）与点击/输入/菜单等自动化命令
- 内置 agent 将观察与动作工具组合为自然语言多步运行
- MCP server 暴露工具集，支持多客户端共享进程与 Streamable HTTP
- 后台语义输入可在应用非前台时完成，需快照与前台同意策略

## 适用场景

- 让 AI agent 观察屏幕并自动化操作 macOS 应用
- 通过 MCP 客户端远程调用桌面自动化工具
- 编写脚本完成窗口管理、菜单操作等 UI 自动化

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: Peekaboo is a macOS CLI and menu-bar app for screen capture, accessibility inspection, and native UI automation. Use
> L27: See MCP setup to connect it to Codex, Claude Code, Cursor, or another MCP client.
> L87: Agent runs need a configured model provider. See agent setup for providers and sessions, or MCP setup to expose Pee

## 星数曲线

```mermaid
xychart-beta
    title "openclaw/Peekaboo 星数(近 25 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 5497 --> 5671
    line [5511, 5521, 5536, 5541, 5555, 5556, 5559, 5561, 5569, 5575, 5576, 5578, 5584, 5594, 5599, 5604, 5607, 5610, 5620, 5627, 5637, 5644, 5645, 5654, 5657]
```

2026-11-24 5,511 → 2026-12-23 5,657（+146）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `cd31c59c7199` · [字段定义](../../DATASET.md)*
