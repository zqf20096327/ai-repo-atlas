# impossibleG/phorminx

⭐ 114 · Rust · MIT · 推送 2026-11-29 · [GitHub](https://github.com/impossibleG/phorminx) · [官网](phorminx.net) · 个人维护

**Windows 本地优先的听写与会议转录应用**

面向 Windows 10/11 用户的本地语音应用：按 Ctrl+Alt+Space 即可说话并在本地识别后插入当前应用，实时转录边说边出；支持 Vosk 快速模式与 Whisper 精确模式（可选 Vulkan GPU）。本地 Ollama 模型做多轮格式化、会议逐句翻译与伴侣助手问答， Investigations 集合本地 OCR 读取的截图与文本卡片并由助手引用作答。语音识别、格式化、搜索、OCR 均在本地运行，音频保留在内存；远程助手与 Messages 等功能默认关闭。当前为 alpha 软件，提供安装包与源码构建文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地语音识别：Vosk 即时模式与 Whisper 精确模式（可选 Vulkan GPU）
- 本地 Ollama 模型实现多轮格式化、会议逐行翻译与伴侣助手
- 本地 OCR 读取截图，助手以卡片引用回答，可导出 Markdown
- Messages 通过内嵌 Arti 客户端经 Tor 点对点传信，无官方服务器

## 适用场景

- 不联网也能把口述内容转成文本并插入任意应用
- 会议中同时转录麦克风与电脑音频并生成翻译
- 整理研究资料：粘贴文本、截图与语音笔记组成可检索的卡片

## 场景标签

`语音识别` `OCR` `知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L36: Dictation: press Ctrl+Alt+Space, speak, the speech is recognized locally, optionally formatted by a local Ollama mo
> L68: Both sides of the call, transcribed and translated: your microphone and computer audio go to two local recognizers,
> L108:  Speech recognition, local formatting, search, OCR and your saved text stay on your computer. Feedback, a remote a

## 星数曲线

```mermaid
xychart-beta
    title "impossibleG/phorminx 星数(近 7 点)"
    x-axis ["2026-10-28", "2026-11-08", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-30"]
    y-axis "stars" 107 --> 200
    line [193, 126, 118, 116, 115, 114, 114]
```

2026-10-28 193 → 2026-11-30 114（-79）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `964a1e6ff89f` · [字段定义](../../DATASET.md)*
