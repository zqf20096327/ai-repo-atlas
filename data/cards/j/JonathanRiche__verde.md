# JonathanRiche/verde

⭐ 41 · Zig · MIT · 推送 2026-12-31 · [GitHub](https://github.com/JonathanRiche/verde) · [官网](https://verdeai.dev) · 个人维护

**AI 编程 agent 的本地桌面平铺工作区：多 agent 并排运行**

用 Zig 编写的原生桌面应用，把多个编码 agent（Codex、Claude Code、Cursor、OpenCode 等）以 GUI 聊天或终端 TUI 形式并排平铺在同一窗口，与终端、内置浏览器共存。通过本地 CLI、ACP 协议或 Agent SDK 驱动用户已安装的 agent，不托管模型、不经代理转发、无遥测。支持审批与中途转向、无头会话守护进程（关窗后任务继续运行）、手机端审批与续聊、Changes 面板按聊天查看并提交改动。提供 Linux/macOS/Windows 安装脚本与安装包，需用户先安装并登录至少一个 provider CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 agent 并排：GUI 聊天与真实终端 TUI 两种形态
- 无头会话守护进程，关窗后 agent 回合继续运行
- 内置浏览器 Design Mode，点选元素即发送视觉上下文给 agent
- 手机端/Web 客户端远程审批、转向与查看 diff

## 适用场景

- 同时运行多个编码 agent 在同一仓库处理不同任务
- 离开工位后在手机上审批与转向正在运行的 agent
- 把聊天、终端、浏览器平铺在一个开发者工作区里
- 按聊天粒度查看文件改动并提交/开 PR

## 场景标签

 · 领域:开发者工具/AI 编程工作区

## 证据(README 行号)

> L50: - **Uses the plans you already have.** Verde drives the provider CLIs on your machine. It does not host models or p
> L90: |**Claude Code**|✓|✓|Claude Agent SDK against your installed Claude Code|

## 星数曲线

```mermaid
xychart-beta
    title "JonathanRiche/verde 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-27", "2026-12-28", "2027-01-01"]
    y-axis "stars" 36 --> 42
    line [37, 39, 40, 41, 41]
```

2026-12-03 37 → 2027-01-01 41（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `8a8aaedb1363` · [字段定义](../../DATASET.md)*
