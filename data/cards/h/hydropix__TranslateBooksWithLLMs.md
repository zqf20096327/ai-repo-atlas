# hydropix/TranslateBooksWithLLMs

⭐ 2,781 · Python · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/hydropix/TranslateBooksWithLLMs) · [官网](https://github.com/hydropix/TranslateBooksWithLLMs/wiki) · 个人维护

**用 LLM 翻译整本书籍与文档的桌面/CLI 工具，保留格式、可断点续译**

TBL 是一个用 AI 翻译书籍、字幕和文档的应用，提供桌面安装包、Web UI（localhost:5000）与 CLI 三种形态。支持 EPUB、SRT、DOCX、PDF、TXT、Markdown、PGN、FB2 格式，按格式保留标签、时间戳与结构；智能分块处理无文件大小限制，checkpoint 系统自动保存进度支持续译。支持 Ollama 本地运行及多家云服务商，可从样本书提取写作风格预设、自动生成术语表，提供 Docker 部署与多设备共享工作区。扫描版 PDF 不支持（无 OCR），PDF/PGN/Markdown/FB2 暂无精修通道。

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

- 支持 8 种格式（EPUB/SRT/DOCX/PDF/TXT/Markdown/PGN/FB2），保留格式与结构
- checkpoint 断点续译，无文件大小限制
- 接入 Ollama 本地模型及 8 类云服务商，支持多 API key 轮换
- 从样本书提取风格预设、NER 自动抽取术语表、Edge-TTS 音频生成

## 适用场景

- 将整本 EPUB 小说翻译成目标语言且保留排版
- 翻译字幕文件并保持时间码同步
- 断网/隐私场景下用 Ollama 本地模型离线翻译
- 翻译已完成的书中修正某个术语而不重新翻译

## 场景标签

 · 领域:翻译/文档工具

## 证据(README 行号)

> L8: A desktop app that translates **books**, **subtitles**, and **documents** with AI - local or cloud. Drop a file, pic
> L61: |**OpenAI-Compatible**|Local or hosted (llama.cpp, LM Studio, vLLM, LocalAI...)|Point to your server's endpoint|

## 星数曲线

```mermaid
xychart-beta
    title "hydropix/TranslateBooksWithLLMs 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2597 --> 2797
    line [2613, 2624, 2630, 2631, 2636, 2639, 2643, 2645, 2649, 2651, 2653, 2663, 2685, 2695, 2700, 2704, 2707, 2710, 2712, 2718, 2721, 2722, 2727, 2736, 2738, 2741, 2781]
```

2026-11-26 2,613 → 2026-12-25 2,781（+168）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `d85a99c47fe7` · [字段定义](../../DATASET.md)*
