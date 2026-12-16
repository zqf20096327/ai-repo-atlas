# DLYZZT/pi-desktop

⭐ 379 · TypeScript · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/DLYZZT/pi-desktop) · [官网](https://pi-desktop.app) · 个人维护 · 中文 README

**为 Pi Coding Agent 提供跨平台桌面工作台的开发者工具**

基于 Electron 43 与 React 19 的桌面应用，将 Pi Coding Agent 封装为本地优先的图形工作台：提供会话管理与流式回复、工具调用执行历史、用户与 Agent 共用的内置 Chromium 浏览器、MCP 服务配置、Git worktree 项目文件管理、Skills/Plugins 管理与 Auto 模型自动路由。普通用户使用 Agent 无需单独安装 Node.js 或 Pi CLI；源码运行需 Node.js 22.x。支持微信、Telegram、飞书/Lark 消息渠道接入，安装包内置 Herdr。采用 Apache-2.0 许可。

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

- 用户与 Agent 共享同一内置 Chromium 浏览器页面，可随时接管
- Auto 虚拟模型按思考级别与决策模型在快/强模型间自动路由
- 通过个人微信、Telegram Bot、飞书/Lark 机器人接入会话
- 受管后台进程面板：readiness、脱敏日志、stdin 与进程树清理

## 适用场景

- 在图形界面中管理 Pi Coding Agent 的多会话与项目文件
- 让 Agent 在受授权控制下操作浏览器完成页面任务
- 通过微信/Telegram/飞书远程与本地 Agent 会话交互
- 集中管理 MCP 服务、模型凭据与 Skills/Plugins

## 场景标签

`编码 Agent` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: **把 Pi Coding Agent 变成真正的桌面工作台。**
> L195: 普通用户使用 Agent 本身无需单独安装 Pi CLI、Pi Coding Agent、Node.js 或 npm；安装桌面应用并配置模型提供商后即可使用。Skills、Plugins 或 Agent 脚本需要额外开发工具时，
> L305: Pi Agent Desktop 是 Pi Coding Agent 的桌面工作台，继续使用 `~/.pi/agent/` 中的会话和配置，因此可以与 CLI 配合使用。

## 星数曲线

```mermaid
xychart-beta
    title "DLYZZT/pi-desktop 星数(近 23 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 339 --> 382
    line [342, 346, 350, 352, 353, 355, 356, 357, 358, 360, 362, 366, 367, 368, 371, 374, 375, 376, 379, 377, 378, 379, 379]
```

2026-11-17 342 → 2026-12-16 379（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `369372308065` · [字段定义](../../DATASET.md)*
