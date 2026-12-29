# Souravdey777/notchling

⭐ 336 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Souravdey777/notchling) · [官网](https://notchling.souravdey.space) · 个人维护

**住在 Mac 刘海里的开源桌面小生物：监控 AI 编码会话、代操作电脑并语音输入**

一个 Electron 编写的 macOS 刘海区（notch）应用，形象为一只小动物 Bob。通过 Claude Code 的 async hooks 及进程扫描接入 Codex、Cursor、OpenCode、Copilot CLI 会话，以方块图与八种状态展示会话进展；提供 computer-use 风格的代操作（自带光标、后果操作前弹 Allow/Cancel）、⇧⌘Space 免提对话与 Fn 按键听写（语音在本机转录）。聊天与听写清理走 Anthropic/Google API key 或本机 Ollama/LM Studio 模型。仅支持 macOS，推荐 Apple Silicon；应用尚未经 Apple 公证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 经 Claude Code hooks 与进程扫描监控五类 AI 编码会话
- 带 Allow/Cancel 确认的 Mac 代操作（computer-use）
- 语音在本机转录，本地模型模式下数据不出机
- 服务端仅绑定 127.0.0.1 且不落盘，命令中敏感参数脱敏

## 适用场景

- 在刘海区一览 Claude Code / Codex 等会话的读写、运行与完成状态
- 让小生物代我在 Mac 上执行锁屏、查端口、复制屏幕文字等操作
- 在任何应用的光标处语音听写邮件、消息或提示词
- 会话完成、PR 就绪、测试失败时在刘海处提醒我

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L12:  An open-source alternative to OpenAI's Skydive that lives in your notch and runs on the model you choose, includin
> L19: - **Your AI coding sessions, at a glance.** Claude Code through its hooks; Codex, Cursor's agent, OpenCode and Copi
> L22: - **Your model, your choice.** Speech is transcribed on your Mac. Chat, hands and dictation clean-up run on Claude 

## 星数曲线

```mermaid
xychart-beta
    title "Souravdey777/notchling 星数(近 12 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 0 --> 369
    line [3, 46, 96, 159, 232, 263, 289, 305, 314, 326, 336, 336]
```

2026-12-18 3 → 2026-12-29 336（+333）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `6c4804e2cd01` · [字段定义](../../DATASET.md)*
