# DLYZZT/pi-desktop

⭐ 377 · TypeScript · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/DLYZZT/pi-desktop) · [官网](https://pi-desktop.app) · 个人维护 · 中文 README

**给 Pi Coding Agent 用户的跨平台桌面工作台**

基于 Electron 43 + React 19 的本地优先桌面应用，为 Pi Coding Agent 提供图形化工作台：会话管理、流式回复、MCP 服务配置、内置 Chromium 浏览器（用户与 Agent 共享页面）、受管后台开发进程、Git worktree 与项目文件管理、Skills/Plugins 管理，以及微信/Telegram/飞书消息渠道接入。支持 Auto 虚拟模型按思考级别自动路由快/强模型。会话与配置留在本机 ~/.pi/agent/，无内部服务器；普通用户无需单独安装 Node.js 或 Pi CLI，依赖应用内置或托管的运行时。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 用户与 Agent 共享同一 Chromium 页面的内置浏览器，权限逐次确认
- Auto 虚拟模型按思考级别与决策模型自动路由快/强模型
- 微信、Telegram、飞书/Lark 消息渠道接入与私聊配对
- 受管开发进程面板：状态、脱敏日志、stdin 与进程树清理

## 适用场景

- 在图形界面里管理 Pi Coding Agent 的会话、工具与模型配置
- 让 Agent 操作浏览器页面并随时人工接管
- 通过微信/Telegram/飞书远程与桌面 Agent 对话
- 用受管进程跑 Vite/Storybook 并与内置浏览器联调

## 场景标签

`编码 Agent` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: **把 Pi Coding Agent 变成真正的桌面工作台。**
> L240: - **Agent Host**：在独立 `utilityProcess` 中运行 Pi Coding Agent，处理会话、文件、配置与扩展
> L303: Pi Agent Desktop 是 Pi Coding Agent 的桌面工作台，继续使用 `~/.pi/agent/` 中的会话和配置，因此可以与 CLI 配合使用。

## 星数曲线

```mermaid
xychart-beta
    title "DLYZZT/pi-desktop 星数(近 22 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 333 --> 383
    line [337, 339, 342, 346, 350, 352, 353, 355, 356, 357, 358, 360, 362, 366, 367, 368, 371, 374, 375, 376, 379, 377]
```

2026-11-14 337 → 2026-12-13 377（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `c045cd8ecee8` · [字段定义](../../DATASET.md)*
