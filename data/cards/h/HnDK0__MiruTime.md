# HnDK0/MiruTime

⭐ 41 · Kotlin · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/HnDK0/MiruTime) · [官网](https://github.com/HnDK0/MiruTime/releases) · 个人维护

**安卓开源小说/漫画/视频阅读器，内置 LLM 翻译与离线阅读**

面向 Android 8.0+ 的开源阅读应用，覆盖小说、漫画与视频三类内容。内容源以 Lua 插件形式从仓库或本地 .lua 文件安装；本地支持 EPUB/FB2/TXT/PDF 导入（各格式有大小上限）及 OPDS 目录。AI 相关功能包括：阅读器内文本翻译（Google/Gemini/OpenAI/Anthropic/DeepL/Yandex 等后端，支持并行对照模式）、漫画页的端侧文字检测+OCR+擦除+重排版翻译流程，以及带后台播放的 TTS。提供 APK 下载与源码构建两条路径，漫画翻译为独立实验版 APK，需约 2.5 GB 空闲内存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Lua 插件制内容源，支持仓库安装与本地 .lua 文件校验安装
- 阅读器内翻译支持 11 种后端，OpenAI 兼容模式可接 OpenRouter/DeepSeek/Ollama/本地 LLM
- 漫画翻译端侧运行：检测、识别（PP-OCRv6，约 68 MB 模型下载）、擦除、回排，仅识别文本上传翻译服务
- 本地 EPUB/FB2/TXT/PDF 导入与 OPDS 2.0/Atom 目录支持，含有声书流式播放

## 适用场景

- 在安卓上通过 Lua 插件源阅读轻小说与漫画并离线下载章节
- 用本地 LLM 或免费翻译后端将外文小说翻译成母语对照阅读
- 端侧翻译漫画对话气泡且不上传页面图片
- 管理本地 EPUB/FB2 图书库并使用 TTS 听书

## 场景标签

`语音合成` `OCR` · 领域:内容生成

## 证据(README 行号)

> L5: Free and open source reader for novels, manga and video on Android.
> L38: - In-reader translation with standard and parallel (original next to translation) modes
> L43: - Manga page translation: on-device text detection, OCR and lettering; only the recognised text goes to the transla

## 星数曲线

```mermaid
xychart-beta
    title "HnDK0/MiruTime 星数(近 16 点)"
    x-axis ["2026-11-26", "2026-11-29", "2026-11-30", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 16 --> 43
    line [18, 19, 21, 22, 24, 25, 26, 27, 28, 29, 35, 36, 37, 39, 41, 41]
```

2026-11-26 18 → 2026-12-25 41（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b1df640bbada` · [字段定义](../../DATASET.md)*
