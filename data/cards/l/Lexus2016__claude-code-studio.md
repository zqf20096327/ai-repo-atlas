# Lexus2016/claude-code-studio

⭐ 148 · JavaScript · 推送 2026-12-30 · [GitHub](https://github.com/Lexus2016/claude-code-studio) · [官网](https://lexus2016.github.io/claude-code-studio/) · 个人维护 · 中文 README

**为 Claude Code CLI 提供的 Web/桌面工作区：聊天、看板与多 agent 编排**

自托管的 Claude Code CLI 图形工作区，支持 Windows/macOS/Linux，以浏览器或桌面应用两种形式运行同一服务器。提供实时聊天（含工具调用展示、思考块持久化）、看板任务队列与定时任务、多 agent 编排、MCP 服务器与技能管理，以及 SSH/Telegram 远程访问。前置要求为已安装并登录的 Claude Code CLI（Pro/Max 订阅）；默认仅监听 localhost，桌面版单用户绑定 127.0.0.1。数据存于 SQLite，Web 版需 Node.js 18+（22.13+ 免本地编译）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Web 与桌面（dmg/exe/AppImage/deb）双形态，共享同一服务器
- 看板任务队列、定时任务与多 agent 编排
- MCP 服务器、技能与 SSH/Telegram 远程访问集成
- CLI 会话导入与思考块持久化查看（含多语言界面）

## 适用场景

- 在浏览器或桌面窗口里使用 Claude Code 而非终端
- 用看板和定时任务组织与审查 Claude 执行的任务
- 通过 SSH 或 Telegram 远程访问自己的 Claude 会话
- 把已有的 Claude Code CLI 会话导入统一界面管理

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: **A self-hosted web and desktop workspace for Claude Code CLI: chat, Kanban tasks, and project management.**
> L66: **Prerequisites:** Node.js 18+ + Claude Code CLI installed and logged in (Claude Pro or Max subscription)
> L26: - **Task organization:** Kanban queues, scheduled jobs, and configurable task workers. Review task results before r

## 星数曲线

```mermaid
xychart-beta
    title "Lexus2016/claude-code-studio 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-16", "2026-12-22", "2027-01-02"]
    y-axis "stars" 145 --> 149
    line [146, 147, 148, 148]
```

2026-12-04 146 → 2027-01-02 148（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `27453a785956` · [字段定义](../../DATASET.md)*
