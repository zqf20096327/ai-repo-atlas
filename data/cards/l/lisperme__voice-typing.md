# lisperme/voice-typing

⭐ 64 · 推送 2026-11-13 · [GitHub](https://github.com/lisperme/voice-typing) · [官网](https://lisper.me) · 组织维护 · 中文 README

**Windows 语音输入应用：按热键说话转文字，BYOK 自带 API key**

面向 Windows 用户的语音打字工具：按 Right Alt 开始/结束，语音经语音识别与文本清理后输入光标所在应用（编辑器、终端、浏览器等）。提供三种运行方式：whisper.cpp+Ollama 完全本机离线、Groq 免费额度云 API、Lisper cloud。BYOK 模式免费，支持任意 OpenAI 兼容端点（URL 以 /v1 结尾），音频不经过 Lisper 服务器。本仓库托管文档、安装指南与 issue 跟踪，应用本身闭源，仅提供 Windows 安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Right Alt 单热键触发，支持 100+ 语言混说
- BYOK 模式接任意 OpenAI 兼容端点，音频不经过官方服务器
- 本机 whisper.cpp+Ollama 可完全离线运行
- 填充词移除、自动标点、个人词典与本地历史记录

## 适用场景

- 在 VS Code / Cursor / 终端里用语音口述代码提示
- 无 GPU 的电脑上用 Groq 免费额度做语音输入
- 需要完全离线时在本机 GPU 上跑 whisper.cpp 和 Ollama
- 用个人词典收录专有名词和代码标识符提高识别准确率

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L5: Lisper is a voice typing app for Windows. Press `Right Alt`, speak, press it again, and clean text is typed into the
> L7: With **BYOK** (bring your own key), Lisper is free. You connect it to a speech recognition service and a text model 
> L71: No. Lisper is free to download, and the app is proprietary. This repository hosts documentation, setup guides and t

## 星数曲线

```mermaid
xychart-beta
    title "lisperme/voice-typing 星数(近 19 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 3 --> 69
    line [8, 12, 15, 19, 22, 25, 28, 31, 34, 37, 40, 43, 46, 49, 52, 55, 58, 64, 64]
```

2026-12-12 8 → 2027-01-02 64（+56）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `0d46bbb18a7c` · [字段定义](../../DATASET.md)*
