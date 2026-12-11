# KenKaiii/pocket-agent

⭐ 31 · TypeScript · MIT · 推送 2026-11-19 · [GitHub](https://github.com/KenKaiii/pocket-agent) · [官网](https://www.kenkais.com) · 个人维护

**驻留菜单栏的个人 AI 助手：持久记忆+定时自动化+Telegram**

运行于 macOS 菜单栏的个人 AI 助手，面向终端用户。核心机制包括：主动抽取并组织用户事实与偏好的持久记忆（SQLite 本地存储，语义检索）、可定时执行的 routine（带工具与浏览器自动化权限的完整 agent 执行）、学习用户协作偏好的 soul 系统、最多 5 个记忆隔离会话、带登录态的浏览器自动化（隐藏窗口/Chrome 调试两种模式）、40+ 技能集成与 MCP 扩展。依赖 Anthropic API key；提供 Mac 安装包与源码开发方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 主动抽取事实的持久记忆，SQLite 本地存储+语义检索
- 定时 routine 执行完整 agent 任务（工具+浏览器自动化）
- 40+ 技能集成与 MCP server 扩展，含终端访问
- Telegram 接入，群聊可绑定独立会话

## 适用场景

- 让助手每天早上汇总日历和 Slack 简报
- 自动化需要登录态的网页操作与数据抓取
- 工作/个人事务用隔离会话分开始终记忆
- 通过手机 Telegram 随时与同一助手对话

## 场景标签

`AI 助手` `浏览器自动化` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L13: **Pocket Agent** is a personal AI that lives in your menu bar 24/7. It remembers everything, learns who you are, an
> L41: These aren't just reminders. They're full agent executions with access to tools, browser automation, and your conve
> L143: Stack: Electron + Claude Agent SDK + SQLite + TypeScript

## 星数曲线

```mermaid
xychart-beta
    title "KenKaiii/pocket-agent 星数(近 4 点)"
    x-axis ["2026-11-12", "2026-12-03", "2026-12-09", "2026-12-11"]
    y-axis "stars" 28 --> 32
    line [29, 30, 31, 31]
```

2026-11-12 29 → 2026-12-11 31（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `da95f7e24ee2` · [字段定义](../../DATASET.md)*
