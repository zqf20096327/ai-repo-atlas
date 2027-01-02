# mustafabushra/WINDOLIVE

⭐ 6 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/mustafabushra/WINDOLIVE) · 个人维护

**Windows 语音+屏幕的 computer-use agent，可换任意模型**

面向 Windows 10/11 的语音与屏幕操作 agent：用户说出或输入指令，它通过 Windows.Graphics.Capture 读取屏幕、用所选模型规划步骤，并经 UI Automation 或鼠标键盘执行，危险操作前有安全门确认。Rust 客户端 + Python 大脑经本地 WebSocket 通信；内置阿拉伯语与英语的免模型快速指令；支持 MCP server 供 Claude Code/Codex/Cursor 驱动。提供 MSI 安装包（内含自带 Python）或源码构建（需 Git、Python 3.11+、Rust）。官方标注状态为 early。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 语音/文本驱动，Esc 两次与接管鼠标键盘即停，密码框不读取
- 模型可换：OpenAI、Claude、Gemini、OpenRouter、DeepSeek 或本地 Ollama/LM Studio/vLLM
- UI Automation 优先、仅在无 UI 树时回退视觉模型；规划与快速判定分模型
- 内置离线快速指令（阿拉伯语多方言与英语）与记忆/教学机制

## 适用场景

- 说一句话让 agent 在 Windows 上打开应用、填写和操作系统界面
- 只用本地模型（Ollama）离线驱动电脑操作
- 通过 MCP 让 Claude Code/Cursor 控制 Windows 桌面
- 绑定单个应用的私密模式下让 agent 只在该应用内操作

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10:  The open-source AI agent for Windows that you talk to. It sees your screen and does the clicking.
> L19: **WINDOLIVE** is a voice-and-screen computer-use agent built for Windows. Say (or type) what you want, "open Notepa
> L27: - 🧠 **Any model.** OpenAI, Anthropic Claude, Google Gemini, OpenRouter, DeepSeek, or a model on your own PC (Ollama

## 星数曲线

```mermaid
xychart-beta
    title "mustafabushra/WINDOLIVE 星数(近 5 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2027-01-02"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 6]
```

2026-12-24 3 → 2027-01-02 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `356ee0239c5c` · [字段定义](../../DATASET.md)*
