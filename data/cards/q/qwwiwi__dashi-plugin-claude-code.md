# qwwiwi/dashi-plugin-claude-code

⭐ 25 · TypeScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/qwwiwi/dashi-plugin-claude-code) · 个人维护

**将运行中的 Claude Code 会话接入 Telegram 的插件**

Dashi 插件把正在运行的 Claude Code 会话连接到 Telegram bot：保持一个持续的交互会话，将手机端消息传入其中，替代每条消息启动一次 claude -p 的网关模式。功能包括多聊天、媒体文件收发、语音转写（本地或云服务）、实时进度消息、终端镜像、权限按钮与会话命令。会话在用户自己的 Linux/macOS 机器上运行，使用用户的 Claude 登录，无独立 API key。安装依赖 Bun 与 Claude Code，通过 git clone 下载后运行 install.sh，并以 systemd/launchctl 启动服务。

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

- 单一持续会话传递消息，保留对话上下文，非逐消息启动进程
- 语音消息转写（本地命令或云服务）、照片/文件收发（≤20MB）
- 实时进度消息、终端镜像、权限确认按钮
- 仅响应白名单用户，发送前隐藏疑似密钥/token 字符串

## 适用场景

- 用手机通过 Telegram 远程操控家里或服务器上的 Claude Code 会话
- 多个群聊各自独立会话，每个会话有自己的规则
- 在外出时通过语音消息向 agent 下达任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L16: **This plugin connects a running Claude Code session to a Telegram bot.** Claude Code is Anthropic's AI agent that 
> L112: **What it does not do.** It is a connection, not an agent framework: it does not split work between agents and doe

## 星数曲线

```mermaid
xychart-beta
    title "qwwiwi/dashi-plugin-claude-code 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-12-04 25 → 2027-01-02 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `026f25a3de2d` · [字段定义](../../DATASET.md)*
