# DO0OG/Ari-VoiceCommand

⭐ 30 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/DO0OG/Ari-VoiceCommand) · [官网](https://ari-voice-command.vercel.app) · 个人维护 · 中文 README

**Windows 语音助手与桌面自动化 agent，支持本地 LLM**

面向 Windows 10/11 的开源语音助手：通过唤醒词、快捷键或桌面角色触发，本地识别执行简单命令，复杂任务由 agent 制定计划并逐步执行、可要求确认。模型可选本地 Ollama、托管服务商或 OpenAI 兼容服务器；语音识别用 Google 或离线 Whisper，合成支持 Edge、本地 CosyVoice3 等；带对话记忆、插件与 SKILL.md/MCP 扩展、Telegram 远程指令，并提供安装包或源码运行两种方式。文档以韩文为主。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 唤醒词/热键/点击触发的语音对话，支持随时打断
- 简单命令本地直接执行，复杂任务逐步规划执行
- 可全本地运行：Ollama + Whisper + CosyVoice3 + 本地嵌入
- 插件、SKILL.md 技能与 MCP 服务器扩展机制

## 适用场景

- 语音控制电脑的音量、截图、启动应用等操作
- 离线环境下用本地模型完成语音助手交互
- 用插件和 MCP 扩展桌面自动化能力
- 设置晨间简报与低电量等主动提醒

## 场景标签

`语音 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L22: Ari is an **open-source AI voice assistant for Windows**. Call it with a wake word or a hotkey, or click the deskto
> L34: |**Model choice**|Use local Ollama models, hosted providers, or any OpenAI-compatible server.|
> L84: With Ollama for the LLM, Whisper for speech recognition, CosyVoice3 for speech synthesis, and local embeddings for 

## 星数曲线

```mermaid
xychart-beta
    title "DO0OG/Ari-VoiceCommand 星数(近 10 点)"
    x-axis ["2026-11-26", "2026-12-02", "2026-12-06", "2026-12-07", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 21 --> 31
    line [22, 23, 24, 25, 26, 27, 28, 29, 30, 30]
```

2026-11-26 22 → 2026-12-25 30（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `607d256d28fb` · [字段定义](../../DATASET.md)*
