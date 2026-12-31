# michael-borck/talk-buddy

⭐ 11 · TypeScript · MIT · 推送 2026-11-21 · [GitHub](https://github.com/michael-borck/talk-buddy) · 个人维护

**面向学生与 ESL 学习者的 AI 口语对话练习桌面应用**

基于 Electron 的跨平台桌面应用，用户选择场景后通过按住麦克风与 AI 进行真实口语对话，覆盖求职面试、客户演示、艰难沟通等场景，结束后获得文本记录与可选分析。语音链路支持两种路径：内置离线引擎（transformers.js 版 Whisper 识别 + Piper 合成，一次性下载约 210MB 模型）或连接 Speaches 云服务器（Kokoro TTS / Faster Whisper）。对话数据与录音记录仅存本机 SQLite 文件，AI 密钥由用户自带。提供安装包与源码构建两种方式。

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

- 离线语音路径：Whisper STT + Piper TTS 在应用内运行，无需联网与 Python
- 多 AI 提供商接入：Anthropic、OpenAI、Gemini、Groq、Ollama 及任意 OpenAI 兼容端点
- 数据本地化存储于 SQLite，录音转写后即丢弃
- 场景库与练习包，支持自定义场景与对话风格

## 适用场景

- 练习英语口语面试或客户演示等高压对话
- 在无网络环境下进行离线语音练习
- 复盘对话记录并查看 AI 对表现的分析

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L5: Practice real-world conversations with an AI partner — job interviews, client presentations, difficult meetings, del
> L20: Everything runs on your computer. Your recordings and transcripts never leave your machine. You bring your own AI k

## 星数曲线

```mermaid
xychart-beta
    title "michael-borck/talk-buddy 星数(近 3 点)"
    x-axis ["2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-27 10 → 2026-12-31 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `d399257df583` · [字段定义](../../DATASET.md)*
