# hydropix/TranslateBooksWithLLMs

⭐ 2,722 · Python · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/hydropix/TranslateBooksWithLLMs) · [官网](https://github.com/hydropix/TranslateBooksWithLLMs/wiki) · 个人维护 · 中文 README

**用 LLM 翻译整本书/字幕/文档，保留格式且可断点续翻**

桌面与 Web 应用：读取 EPUB、SRT、DOCX、PDF、TXT、Markdown、PGN、FB2 等格式，按块调用 LLM 翻译为完整译文文件，保留原有格式、样式与时间轴。支持从样书提取风格预设、自动生成术语表与风格、checkpoint 断点续翻、OCR 清理与二次润饰选项，以及 Edge-TTS 生成音频。翻译完成后可经 ntfy/Discord/Slack 等 webhook 推送通知。Windows/macOS 提供安装包，也可源码运行或 Docker 部署；Web 界面默认在 localhost:5000，多设备共享同一工作区。扫描版 PDF（无 OCR）不支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 EPUB/SRT/DOCX/PDF/TXT/Markdown/PGN/FB2 格式，保留格式与结构
- checkpoint 断点续翻与智能分块，无文件大小限制
- 支持 Ollama 本地与多云端 provider，API key 自动轮换
- 自动术语表/风格提取、二次润饰、Edge-TTS 音频生成

## 适用场景

- 把整本 EPUB 电子书翻译成目标语言且保留排版
- 翻译字幕文件并保持时间轴同步
- 用本地 Ollama 模型离线翻译文档，内容不出本机
- 批量翻译中保持术语一致（术语表/风格预设）

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L8: A desktop app that translates **books**, **subtitles**, and **documents** with AI - local or cloud. Drop a file, pic
> L35: - **Free & local** - Install Ollama and pull a model (e.g. `ollama pull qwen3:14b`). Nothing leaves your machine.
> L61: |**OpenAI-Compatible**|Local or hosted (llama.cpp, LM Studio, vLLM, LocalAI...)|Point to your server's endpoint|

## 星数曲线

```mermaid
xychart-beta
    title "hydropix/TranslateBooksWithLLMs 星数(近 26 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 2590 --> 2734
    line [2602, 2604, 2605, 2608, 2613, 2624, 2630, 2631, 2636, 2639, 2643, 2645, 2649, 2651, 2653, 2663, 2685, 2695, 2700, 2704, 2707, 2710, 2712, 2718, 2721, 2722]
```

2026-11-21 2,602 → 2026-12-20 2,722（+120）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `266b62d59e53` · [字段定义](../../DATASET.md)*
