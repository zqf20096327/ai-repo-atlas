# DLYZZT/pi-desktop

⭐ 387 · TypeScript · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/DLYZZT/pi-desktop) · [官网](https://pi-desktop.app) · 个人维护 · 中文 README

**给 Pi Coding Agent 用户的跨平台桌面工作台**

基于 Electron 43 + React 19 的本地优先桌面应用，将 Pi Coding Agent 封装为桌面工作台：提供会话管理、项目文件浏览、Git worktree、受管后台进程、内置 Chromium 浏览器（用户与 Agent 共享页面）、MCP 服务配置、Skills/Plugins 管理与 Auto 自动路由。支持微信、Telegram、飞书/Lark 消息渠道接入。安装包内置 Pi 1.11.0 与 Herdr 0.9.5，普通用户无需单独安装 CLI 或 Node.js；会话与配置读取 ~/.pi/agent/，可与 Pi CLI 共存配合。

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

- 用户与 Agent 共享同一页面的内置 Chromium 浏览器，带分级授权
- Auto 虚拟模型按思考级别/决策模型自动路由快强模型
- MCP 服务管理：stdio/HTTP、OAuth 登录、工具浏览
- 微信/Telegram/飞书/Lark 消息渠道与独立 Pi Session

## 适用场景

- 在图形界面中管理 Pi Coding Agent 的会话、模型与工具权限
- 让 Agent 在受管浏览器中执行页面操作并与用户共享登录态
- 通过微信或飞书远程与桌面 Agent 对话

## 场景标签

`浏览器自动化` `编码 Agent` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L5: **把 Pi Coding Agent 变成真正的桌面工作台。**
> L198: v1.0.0 内置 Pi Coding Agent 1.11.0 和 Herdr 0.9.5。右侧“终端”面板可以同时管理本地 Shell 与 Herdr Agent，支持按项目恢复标签、从当前目录启动本机 Agent、只读观察
> L247: - **Agent Host**：在独立 `utilityProcess` 中运行 Pi Coding Agent，处理会话、文件、配置与扩展

## 星数曲线

```mermaid
xychart-beta
    title "DLYZZT/pi-desktop 星数(近 20 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 356 --> 388
    line [358, 360, 362, 366, 367, 368, 371, 374, 375, 376, 379, 377, 378, 379, 381, 382, 383, 384, 385, 386]
```

2026-11-27 358 → 2026-12-26 386（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `6e3c0299efe7` · [字段定义](../../DATASET.md)*
