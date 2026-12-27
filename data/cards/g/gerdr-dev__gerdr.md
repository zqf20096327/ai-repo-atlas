# gerdr-dev/gerdr

⭐ 17 · Go · MIT · 推送 2026-12-25 · [GitHub](https://github.com/gerdr-dev/gerdr) · [官网](https://gerdr.dev) · 个人维护 · 中文 README

**多编码代理的统一桌面/浏览器窗口：分屏会话与远程操控**

一个 Electron/浏览器客户端，把 Claude Code、Codex 及任意 ACP 代理（Gemini CLI、opencode 等）放进带分屏、标签页与工作区的单窗口，代理的审批与提问以卡片形式一键处理，命令输出与子代理转录可查看，支持 worktree 并行开发与手机远程操控。内置 Superagent 面板：接收 Slack/Feishu 消息生成任务、分派给代理 worker、跨重启唤醒等待中的代理。提供 macOS/Windows 安装包、Android/iOS 应用、终端启动的 HTTP 服务及可编程的 UI 面板与 TypeScript 插件商店。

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

- 支持 Claude Code、Codex 与任意 ACP 代理，多账户并列
- Superagent 面板：Slack/Feishu 消息转任务并分派代理执行
- 审批/提问以卡片交互，支持代理间互相通信
- UI 可由代理现场修改，带 TypeScript 插件与商店

## 适用场景

- 在一个窗口里并行管理多个编码代理会话
- 手机上继续查看并指挥正在工作的代理
- 把 Slack/飞书上的请求转成任务交给代理处理

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L15: **One window for all your coding agents.**
> L57: - **beyond Claude and Codex** — several accounts side by side, any ACP agent (Gemini CLI `gemini --acp`, Antigravit
> L80: - Desktop app (macOS / Windows) or any browser; connect from phones or other computers over LAN QR, Gerdr Connect (

## 星数曲线

```mermaid
xychart-beta
    title "gerdr-dev/gerdr 星数(近 8 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-02", "2026-12-10", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27"]
    y-axis "stars" 7 --> 18
    line [8, 9, 10, 12, 14, 16, 17, 17]
```

2026-11-28 8 → 2026-12-27 17（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `388e130e0b7f` · [字段定义](../../DATASET.md)*
