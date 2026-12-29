# DLYZZT/pi-desktop

⭐ 388 · TypeScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/DLYZZT/pi-desktop) · [官网](https://pi-desktop.app) · 个人维护 · 中文 README

**给 Pi Coding Agent 用户的跨平台桌面工作台**

基于 Electron 的本地优先桌面应用，为 Pi Coding Agent 提供图形化工作环境：会话管理与流式回复、工具调用执行树、项目文件与 Git worktree 管理、内置 Chromium 浏览器供用户与 Agent 共享操作、MCP 服务配置、Skills/Plugins 管理，以及微信、Telegram、飞书/Lark 消息渠道接入。会话与配置存于本机 ~/.pi/agent/，可与 Pi CLI 共用数据；普通用户无需安装 Node.js 即可使用 Agent，Skills 等开发场景按需安装私有运行时。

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

- 会话管理、执行历史与工具调用父子树展示
- 用户与 Agent 共享的内置浏览器及分级授权机制
- Auto 虚拟模型按思考级别在快/强/决策模型间自动路由
- 微信/Telegram/飞书消息渠道接入与外部会话绑定

## 适用场景

- 不想用终端 TUI，希望在图形界面里使用 Pi Coding Agent
- 让 Agent 在受控授权下操作浏览器完成页面任务
- 通过微信/Telegram/飞书远程与 Agent 会话交互
- 在桌面端管理 MCP 服务、Skills 与 Plugins

## 场景标签

`编码 Agent` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: **把 Pi Coding Agent 变成真正的桌面工作台。**
> L253: - **Agent Host**：在独立 `utilityProcess` 中运行 Pi Coding Agent，处理会话、文件、配置与扩展
> L316: Pi Agent Desktop 是 Pi Coding Agent 的桌面工作台，继续使用 `~/.pi/agent/` 中的会话和配置，因此可以与 CLI 配合使用。

## 星数曲线

```mermaid
xychart-beta
    title "DLYZZT/pi-desktop 星数(近 21 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 360 --> 390
    line [362, 366, 367, 368, 371, 374, 375, 376, 379, 377, 378, 379, 381, 382, 383, 384, 385, 386, 387, 388, 388]
```

2026-11-30 362 → 2026-12-29 388（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `b3c11410a420` · [字段定义](../../DATASET.md)*
