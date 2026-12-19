# Souravdey777/notchling

⭐ 96 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Souravdey777/notchling) · [官网](https://notchling.souravdey.space) · 个人维护

**住进 Mac 刘海区的 Claude Code 会话监控与桌面 AI 助手**

一个 Electron 桌面应用，在 macOS 刘海区渲染三维角色 Bob：通过 Claude Code 的异步命令 hook 接收会话事件，在刘海下方展示每个会话的卡片（PR 就绪、测试失败、会议临近等）。支持自然语言对话（需自带 Anthropic API key，回复用 Claude Haiku）、本地语音听写（Apple 语音识别或可选 whisper-cli）、本地 TTS（Kokoro-82M，可选 Chatterbox 声音克隆）、以及带 Allow/Cancel 确认的 Mac 桌面操作。服务器仅绑定 127.0.0.1，不落盘事件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 async command hook 监听 Claude Code 会话事件，不阻塞会话
- ⇧⌘Space 免提交谈；按住 Fn 全局听写，本地转写后由小模型清理格式
- 执行桌面操作前弹出 Allow/Cancel 二分钟倒计时确认
- 本地语音：Apple 语音识别/可选 whisper-cli，TTS 用 Kokoro-82M 或 Chatterbox 克隆

## 适用场景

- 跑多个 Claude Code 会话时在刘海区一瞥各会话状态
- 语音口述邮件或聊天消息，自动清理后输入到当前应用
- 让助手代为操作 Mac 并在执行前逐项确认

## 场景标签

`AI 助手` `GUI 自动化` `语音识别` `语音合成` · 领域:效率与自动化

## 证据(README 行号)

> L9:  An open-source alternative to OpenAI's Skydive that lives in your notch and runs on the model you choose, including
> L68: Claude Code --(async command hook: curl POST, 1 s timeout)--> 127.0.0.1:4848/event
> L112: - Needs `ANTHROPIC_API_KEY`, either in the server's environment or in `~/.bob/.env` (loaded at start; the environm

## 星数曲线

```mermaid
xychart-beta
    title "Souravdey777/notchling 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-19"]
    y-axis "stars" 0 --> 50
    line [3, 46]
```

2026-12-18 3 → 2026-12-19 46（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `b062cdba0b65` · [字段定义](../../DATASET.md)*
