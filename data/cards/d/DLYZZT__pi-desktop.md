# DLYZZT/pi-desktop

⭐ 362 · TypeScript · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/DLYZZT/pi-desktop) · [官网](https://pi-desktop.app) · 个人维护 · 中文 README

**为 Pi Coding Agent 提供本地优先的跨平台桌面工作台**

基于 Electron 43 + React 19 的桌面应用，将 Pi Coding Agent 封装为桌面工作台：提供会话管理、流式回复、工具调用执行树、项目文件与 Git worktree 管理、内置共享浏览器、MCP 服务配置、Skills/Plugins 管理与模型自动路由。支持微信、Telegram、飞书/Lark 消息渠道接入，会话与配置存于本机 `~/.pi/agent/`。普通用户无需单独安装 Pi CLI 或 Node.js；Skills、Plugins 开发需要额外工具，源码运行需 Node.js 22.19+。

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

- 会话、工具调用执行树与上下文压缩状态的可视化管理
- 用户与 Agent 共享同一 Chromium 页面的内置浏览器与权限体系
- Auto 虚拟模型按思考级别或决策模型自动路由快/强模型
- 微信/Telegram/飞书消息渠道接入，外部对话绑定本地会话

## 适用场景

- 在桌面端管理 Pi Coding Agent 的多个编码会话
- 让 Agent 在受控浏览器中操作网页并与用户共享页面
- 通过 IM 远程与本地编码 Agent 交互
- 统一管理模型凭据、MCP 服务与 Skills/Plugins

## 场景标签

`编码 Agent` `浏览器自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L5: **把 Pi Coding Agent 变成真正的桌面工作台。**
> L248: - **Agent Host**：在独立 `utilityProcess` 中运行 Pi Coding Agent，处理会话、文件、配置与扩展
> L311: Pi Agent Desktop 是 Pi Coding Agent 的桌面工作台，继续使用 `~/.pi/agent/` 中的会话和配置，因此可以与 CLI 配合使用。

## 星数曲线

```mermaid
xychart-beta
    title "DLYZZT/pi-desktop 星数(近 23 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 281 --> 369
    line [292, 295, 299, 301, 304, 310, 312, 288, 333, 336, 337, 339, 342, 346, 350, 352, 353, 355, 356, 357, 358, 360, 362]
```

2026-10-27 292 → 2026-11-29 362（+70）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `1300b434d696` · [字段定义](../../DATASET.md)*
