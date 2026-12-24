# niyongsheng/PinShell

⭐ 12 · Swift · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/niyongsheng/PinShell) · [官网](https://pinshell.looplooptech.com/) · 个人维护 · 中文 README

**给 AI Agent 提供置顶 HTML 桌面窗口的 macOS 原生外壳**

PinShell 是一款 macOS 菜单栏应用，为 Agent 在屏幕上呈现始终置顶的 HTML/CSS/JS 界面，自身仅是轻量原生外壳（NSPanel + WKWebView）。支持 Desktop Overlay 与 Menu Bar Popover 两种显示模式、点击穿透、透明度、热重载；通过 MCP 服务器与 CLI 共享同一控制套接字，页面可向 Agent 回推事件；内置 14 个官方模板的控制台模板库，支持添加 HTTPS 模板库、应用内 SHA-256 校验更新。面向希望让 Agent 与用户实时沟通、展示内容、提问应答的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 为 Agent 提供跨 Spaces 置顶 HTML 界面，支持点击穿透/透明度/热重载
- MCP 服务器与 CLI 共享控制套接字，页面可回推事件
- 内置 14 个官方模板库，支持自定义 HTTPS 模板源
- 提供 SKILL.md 供具备 shell 能力的 Agent 使用

## 适用场景

- 让 Agent 在桌面实时展示任务进度与状态面板
- Agent 通过弹窗向用户提问并接收回应
- 把待办、番茄钟、系统监控等模板固定在桌面上

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L10: **A real-time desktop window built for AI.** PinShell gives agents an always-on-top HTML interface on the user's sc
> L20: - MCP server and CLI share one control socket; pages can push events back to the agent.
> L66: ## MCP

## 星数曲线

```mermaid
xychart-beta
    title "niyongsheng/PinShell 星数(近 4 点)"
    x-axis ["2026-12-16", "2026-12-20", "2026-12-21", "2026-12-24"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-16 10 → 2026-12-24 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `e3a3d5b6451a` · [字段定义](../../DATASET.md)*
