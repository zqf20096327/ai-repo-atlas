# Souravdey777/notchling

⭐ 353 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/Souravdey777/notchling) · [官网](https://notchling.souravdey.space) · 个人维护

**驻留 Mac 刘海区的开源桌面助手：盯 AI 编码会话、代操作电脑并语音听写**

一款 macOS Electron 应用，形象是住在刘海里的小生物 Bob：通过 Claude Code hooks 与进程扫描监视 Codex、Cursor agent、OpenCode、Copilot CLI 等编码会话，以刘海岛卡片展示状态；接受自然语言指令在 Mac 上代为操作，操作前弹 Allow/Cancel 确认；支持⇧⌘Space 语音对话与按住 Fn 的全局听写。模型可选 Claude/Gemini API key 或本机 Ollama/LM Studio（默认 qwen3-vl:8b-instruct），本机模式下数据不出 Mac。仅支持 macOS，建议 Apple Silicon，MIT 许可，提供 .dmg/Homebrew 安装，尚未通过 Apple 公证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 async hooks 与进程扫描监视多种 AI 编码会话，无需额外配置
- 代操作 Mac 前弹出 Allow/Cancel 确认，简单操作（锁屏、暗色模式等）无需模型
- 全局听写与语音对话，语音转写在本机完成
- 模型可切换：Claude/Gemini API 或本机 Ollama/LM Studio，本机模式数据不出机

## 适用场景

- 在刘海区一眼掌握 Claude Code 等编码会话的进度
- 用自然语言让助手代我操作 Mac 并逐步确认
- 在任何输入框按住 Fn 口述内容由 AI 清理后打出
- 离线/隐私场景下用本机模型驱动全部功能

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L16: - **Your AI coding sessions, at a glance.** Claude Code through its hooks; Codex, Cursor's agent, OpenCode and Copi
> L19: - **Your model, your choice.** Speech is transcribed on your Mac. Chat, hands and dictation clean-up run on Claude 
> L143: |**Claude** (default)|`ANTHROPIC_API_KEY`|`claude-haiku-5-5` / `claude-sonnet-5-5`|

## 星数曲线

```mermaid
xychart-beta
    title "Souravdey777/notchling 星数(近 15 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 386
    line [3, 46, 96, 159, 232, 263, 289, 305, 314, 326, 336, 350, 351, 352, 352]
```

2026-12-18 3 → 2027-01-02 352（+349）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `8ff23abbc60e` · [字段定义](../../DATASET.md)*
