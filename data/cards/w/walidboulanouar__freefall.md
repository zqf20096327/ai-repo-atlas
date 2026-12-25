# walidboulanouar/freefall

⭐ 42,601 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/walidboulanouar/freefall) · [官网](freefall.run) · 个人维护

**面向 Mac/Win/Linux 用户的语音+屏幕桌面自动化 agent**

Freefall 是一款语音与屏幕 agent 桌面应用：把屏幕流与语音流交给规划模型，逐行生成命令（click/type/scroll 等）并在本机执行，快决策模型处理即时判断，每条命令经安全门控；常用指令（如 scroll down）走本地命令语法，无模型调用。模型可用 OpenAI、Anthropic、Gemini、OpenRouter 或本地 Ollama/LM Studio/vLLM。macOS 14+ Apple silicon 原生支持，Windows/Linux 处于 preview，未签名的 DMG 首次打开需手动放行。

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

- 边说话边执行：屏幕流+语音流驱动规划模型逐行输出命令
- 任意模型接入：vendor:model 字符串选择 OpenAI/Anthropic/Gemini/OpenRouter/Ollama/vLLM 等
- 本地语音转写 whisper-local，多语言语音指令（zh/fr/de 等）
- Esc 两次全停、dry-run 默认、安全门控与本地 JSONL 六项计时日志

## 适用场景

- 说一句话让 agent 在屏幕上完成点击、输入、滚动操作
- 本地 Ollama/Whisper 模型离线跑语音桌面助手
- 通过 MCP 让 Claude Code/Cursor 等 agent 操作屏幕任务

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9:  The #1 open-source alternative to OpenAI Skydive. Talk, it clicks.
> L11:  Freefall in motion: you say what you want, and the Freefall companion flies to the right spot on screen and does i
> L13: Freefall is a voice and screen agent for Mac, Windows and Linux (Windows and Linux in preview) that works with any 

## 星数曲线

```mermaid
xychart-beta
    title "walidboulanouar/freefall 星数(近 10 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 0 --> 46703
    line [1577, 10540, 24865, 29952, 33274, 35725, 38434, 40056, 41480, 42601]
```

2026-12-16 1,577 → 2026-12-25 42,601（+41,024）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `226a99887214` · [字段定义](../../DATASET.md)*
