# AnbumathiVendan/WhiteDictate

⭐ 4 · Swift · MIT · 推送 2026-12-20 · [GitHub](https://github.com/AnbumathiVendan/WhiteDictate) · [官网](https://anbumathivendan.github.io/WhiteDictate/) · 个人维护

**macOS 本地语音听写应用，含 AI 后处理与 Markdown 笔记**

面向 macOS（Apple Silicon）用户的本地语音听写工具：通过 transcribe.cpp 与 Apple Metal 运行本地 .gguf 语音模型，或使用 macOS 内置语音识别，将语音转写为文本并可粘贴/复制交付。可选接入多家 AI 服务做听写后处理、翻译与文本润色，带按应用自动切换的 Smart App Profiles、语音词条与自动学习、可选中的文本格式化、可编辑的 Markdown Notetaker、离线音频文件转写与历史统计。提供 Homebrew、dmg 安装包与源码构建；语音权重由用户运行时另行下载。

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

- 本地 .gguf 语音模型经 Apple Metal 离线转写，或使用 macOS 内置语音识别
- 可选 AI 后处理，支持 Gemini/OpenAI/Anthropic/Groq/OpenRouter/Mistral/DeepSeek 及本地 Ollama/LM Studio
- Voice Translation 输出英语或翻译至多语种，含 Whisper translate 本地路径
- 可编辑 Markdown Notetaker、自定义词典与语音片段、WPM/省时统计与 JSON 备份

## 适用场景

- 在 Mac 上离线将语音转写为文本并粘贴到任意应用
- 口述内容自动整理为规范英文或翻译成多语种
- 针对 Mail/Slack/VS Code 等不同应用自动切换听写风格
- 录制语音笔记并保存为可编辑的 Markdown 文件

## 场景标签

`语音识别` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: Fast, private, on-device macOS voice dictation powered by **local speech models** (`transcribe.cpp` + Apple Metal) o
> L13: - **AI-Enhanced Dictation (`⇧⌥Q`) & Smart App Profiles**: Optional app-aware post-processing across **Google Gemini

## 星数曲线

```mermaid
xychart-beta
    title "AnbumathiVendan/WhiteDictate 星数(近 3 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-25"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-19 3 → 2026-12-25 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `ba9c5269f45e` · [字段定义](../../DATASET.md)*
