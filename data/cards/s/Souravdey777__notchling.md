# Souravdey777/notchling

⭐ 289 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Souravdey777/notchling) · [官网](https://notchling.souravdey.space) · 个人维护

**居住在 Mac 刘海里的 AI 会话陪伴与电脑操作助手**

macOS 刘海处的桌面宠物式应用：通过 Claude Code 的 hooks 或进程扫描监视 Codex、Cursor、OpenCode、Copilot CLI 等 AI 编码会话并以动画状态展示；提供 Agent 式电脑操作（操作前需 Allow/Cancel 确认）、⇧⌘Space 语音对话与全局听写。聊天/听写走 Anthropic 或 Gemini API key，或本机 Ollama/LM Studio 本地模型，语音转写在本机完成。以 Electron 应用分发（.dmg/Homebrew），本地服务器仅绑定 127.0.0.1，事件不落盘。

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

- 通过 async hooks 监视 Claude Code 会话，Codex/Cursor/OpenCode/Copilot CLI 经进程扫描零配置接入
- Agent 电脑操作带 Allow/Cancel 确认与 2 分钟倒计时超时
- 支持 Claude/Gemini API 或本地 Ollama/LM Studio 模型，本地模式下数据不出 Mac
- 环境提醒：电池、CPU、磁盘、日历、专注计时、音乐播放

## 适用场景

- 刘海处一览多个 AI 编码会话的进行与完成状态
- 语音或文字让助手在本机执行简单操作
- 在任何输入框中用 Fn 键全局听写并自动清理文稿

## 场景标签

`AI 助手` `GUI 自动化` `语音识别` · 领域:效率与自动化

## 证据(README 行号)

> L12:  An open-source alternative to OpenAI's Skydive that lives in your notch and runs on the model you choose, includin
> L20: - **Hands.** Ask him to do something on your Mac and he does it while you watch, with his own cursor, asking **Allo
> L22: - **Your model, your choice.** Speech is transcribed on your Mac. Chat, hands and dictation clean-up run on Claude 

## 星数曲线

```mermaid
xychart-beta
    title "Souravdey777/notchling 星数(近 7 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 0 --> 317
    line [3, 46, 96, 159, 232, 263, 289]
```

2026-12-18 3 → 2026-12-24 289（+286）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `d9e022a05403` · [字段定义](../../DATASET.md)*
