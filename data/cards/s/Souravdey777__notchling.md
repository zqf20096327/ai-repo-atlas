# Souravdey777/notchling

⭐ 46 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Souravdey777/notchling) · [官网](https://notchling.souravdey.space) · 个人维护

**住在 Mac 刘海里的 Claude Code 会话监控与语音/操作助手**

一个 Electron 桌面应用，在 macOS 刘海处显示一只宠物形象：通过 Claude Code 的异步 hook 事件实时展示每个会话的读取/编辑/运行状态，另外提供三类功能——自然语言指挥其操作 Mac（带 Allow/Cancel 确认）、⇧⌘Space 语音对话、按住 Fn 在任意光标处听写。语音转写默认走 Apple 本地语音识别，可选 whisper-cpp；聊天与整理依赖用户自备的 Anthropic API key（Claude Haiku）。仅支持 macOS，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 async command hook 读取 Claude Code 事件，以刘海岛动画展示会话状态
- computer-use 式操作 Mac：自有光标执行步骤，关键操作前 Allow/Cancel 确认
- 本地语音转写（Apple 语音或可选 whisper-cpp ggml 模型）与 Fn 听写整理
- 本地 TTS：内置 Kokoro-82M，可选 Chatterbox Turbo 声音克隆

## 适用场景

- 写代码时在刘海处一眼掌握多个 Claude Code 会话进度
- 用语音让助手替我操作 Mac 上的应用
- 按住 Fn 把口述内容整理成邮件/消息/提示词并输入

## 场景标签

`GUI 自动化` `语音合成` `语音识别` · 领域:效率与自动化

## 证据(README 行号)

> L9:  An open-source alternative to OpenAI's Skydive that lives in your notch and runs on the model you choose, including
> L16: - **Your Claude Code sessions, at a glance.** He reacts as each session reads, edits, runs and finishes. Only a que
> L17: - **Hands.** Ask him to do something on your Mac and he does it while you watch, with his own cursor, asking **Allo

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `63312988d952` · [字段定义](../../DATASET.md)*
