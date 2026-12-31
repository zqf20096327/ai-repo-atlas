# zen-builds/DeskPincer

⭐ 3 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/zen-builds/DeskPincer) · 个人维护

**开源桌面 computer-use agent：语音/文字让 AI 操作你的电脑**

用 Rust 编写的 macOS 与 Windows 桌面 computer-use agent：读取屏幕截图与窗口文本，通过移动鼠标和键入来执行用户以语音或文字下达的任务，执行前对发送、购买、删除类操作求确认，Esc 可随时中断。语音在本地转为文字，不上传音频。支持通过 Claude Code、Codex、Copilot 等已登录应用、自有 API key（Anthropic/OpenAI/Google/OpenRouter）或 Ollama 等本地模型接入，无自建账号与服务端。提供安装包，也可自行编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取屏幕、控制鼠标键盘的 computer-use agent，语音或文字驱动
- 多后端接入：已登录 CLI 应用、API key、Ollama/LM Studio/llama.cpp/vLLM 本地模型
- 本地 Whisper 语音转文字，音频不出本机
- 发送/购买/删除前求确认，Esc 随时停止，无账号与遥测

## 适用场景

- 让 AI 在 Lightroom 等已有应用里代为完成操作
- 完全本地化运行，数据不出自己的电脑
- 用语音代替键入来操控桌面

## 场景标签

`GUI 自动化` `语音识别` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L20: DeskPincer is a computer-use agent for your desktop: it reads the screen, moves the mouse and types, by voice or by
> L28: - **Any AI.** Use the plan you already have through Claude Code, Codex, Copilot and others, your own API key, or a 
> L46: |AI|Claude, ChatGPT, Gemini, Copilot, OpenRouter, Ollama and others|OpenAI's models|

## 星数曲线

```mermaid
xychart-beta
    title "zen-builds/DeskPincer 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `e88970059885` · [字段定义](../../DATASET.md)*
