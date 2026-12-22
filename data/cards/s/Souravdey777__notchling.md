# Souravdey777/notchling

⭐ 232 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Souravdey777/notchling) · [官网](https://notchling.souravdey.space) · 个人维护

**驻留 Mac 刘海区的桌面 AI 伴侣：盯会话、操作电脑、语音输入**

一款 macOS Electron 应用，以刘海区小岛形式存在：通过 Claude Code 的 hooks 或进程扫描监控 Codex、Cursor、OpenCode、Copilot CLI 等 AI 编码会话，并显示 PR、构建失败、日程等事件卡片；支持以带确认弹窗的 computer-use 方式操作 Mac（简单操作无需模型）；支持语音对话与全局按键听写，文字经清理后输入光标处。模型可选 Anthropic、Gemini API key 或本机 Ollama/LM Studio 本地模型，本地模式数据不出机。服务器仅绑定 127.0.0.1，不落盘事件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 监控 Claude Code/Codex/Cursor 等编码会话并在刘海区展示状态卡片
- computer-use 式操作 Mac，重要动作前弹出 Allow/Cancel 确认
- 语音转写在本机完成；听写文字经清理后输入当前应用光标处
- 模型可选 Claude、Gemini 或本机 Ollama/LM Studio，本地模式数据不出机

## 适用场景

- 多个 AI 编码会话并行时在刘海区一眼掌握各自状态
- 用自然语言让 AI 代为执行 Mac 上的操作并逐步观看
- 在任意应用中按住 Fn 语音听写，自动清理后输入文字

## 场景标签

`GUI 自动化` `语音识别` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L16: - **Your AI coding sessions, at a glance.** Claude Code through its hooks; Codex, Cursor's agent, OpenCode and Copi
> L17: - **Hands.** Ask him to do something on your Mac and he does it while you watch, with his own cursor, asking **Allo
> L18: - **Talk and dictate.** ⇧⌘Space to talk to him hands-free. Hold **Fn** anywhere to dictate: what you say is cleaned

## 星数曲线

```mermaid
xychart-beta
    title "Souravdey777/notchling 星数(近 5 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 0 --> 254
    line [3, 46, 96, 159, 232]
```

2026-12-18 3 → 2026-12-22 232（+229）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `86e85ea090ad` · [字段定义](../../DATASET.md)*
