# qwwiwi/dashi-plugin-claude-code

⭐ 25 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/qwwiwi/dashi-plugin-claude-code) · 个人维护

**把 Claude Code 会话接入 Telegram 的插件，手机远程操控**

该插件将一个持续运行的 Claude Code 终端会话连接到 Telegram bot：用户从手机发消息、照片或语音，会话在同一聊天中执行并回复。保持单一交互会话而非每条消息新建 claude -p 进程，会话记住历史；提供实时进度消息、终端镜像、置顶状态卡、权限按钮、/stop /compact 等命令与多群聊支持。语音需外接识别服务（Loore/Groq key）。运行依赖 Claude Code v2.1.80+、Bun 1.3.9+ 与 tmux，仅支持 Linux/macOS，安装器默认 bypassPermissions，需用非 root 账户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一持续会话接入 Telegram，免每条消息新建进程
- 实时进度消息与 tmux 终端镜像
- 权限按钮、会话对话框、按键面板等远程操控
- 语音消息转文本（Loore 或 Groq key）

## 适用场景

- 离开电脑时用手机继续指挥 Claude Code 干活
- 在 Telegram 里远程查看终端输出与任务进度
- 一个 bot 服务多个聊天，各自独立会话与规则

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L16: **This plugin connects a running Claude Code session to a Telegram bot.** Claude Code is Anthropic's AI agent that 
> L112: **What it does not do.** It is a connection, not an agent framework: it does not split work between agents and doe
> L108: **A session instead of one-off runs.** A common way to connect Claude to Telegram is to start a separate `claude -

## 星数曲线

```mermaid
xychart-beta
    title "qwwiwi/dashi-plugin-claude-code 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-11-27 25 → 2026-12-26 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `3bac9556a1df` · [字段定义](../../DATASET.md)*
