# ayumu-ml/Omnitome

⭐ 67 · JavaScript · AGPL-3.0 · 推送 2026-11-21 · [GitHub](https://github.com/ayumu-ml/Omnitome) · [官网](https://github.com/ayumu-ml/Omnitome/releases) · 个人维护

**本地优先 AI 阅读应用：有损边界语义压缩与可溯源引用**

基于 Tauri v2 的 Windows 桌面阅读应用，核心机制是「有损边界语义压缩」（约 7:1 压缩比、每章 250–360 词）而非摘要：将 PDF/EPUB/DOCX 等文档切成数学均衡的语义片段，每个合成句子带可点击引用徽章，无法对齐原文的句子以虚线下标标记为缺陷。面向阅读长篇网文与技术书籍的用户。默认零数据外传，本地推理用 Ollama/LM Studio，也可接入 OpenRouter/Gemini/Claude/OpenAI API；本地嵌入/重排/TTS 模型（BGE-M3、BGE Reranker v2、Kokoro-82M）经 FP16 CUDA 运行，要求最低 4GB VRAM。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 有损边界语义压缩（~7:1），每章 250–360 词并保留完整上下文
- 每个合成句子带可点击引用徽章，未验证句子标记为缺陷
- 100% 本地运行：SQLite 本地存储，支持 Ollama/LM Studio 离线推理
- 端侧 Kokoro-82M 神经语音朗读，含句子级同步跟踪

## 适用场景

- 快速消化上千章网文或千页技术书而不丢关键细节
- 核验 AI 压缩阅读内容与原文的一致性（点击引用回溯）
- 离线/隔离环境下私密阅读与文档处理
- 本地神经网络语音听书

## 场景标签

`文档问答` `文档解析` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L5:  A Local-First Neural Reading System with Loss-Bounded Semantic Compression, Deterministic Vector Provenance, and On
> L74: Every single synthesized sentence in an Omni Chapter carries an interactive, clickable citation badge (e.g., `[p12]
> L83: * **GPU / VRAM:** Minimum **4 GB VRAM** (e.g., NVIDIA GeForce RTX 3050 Laptop GPU or desktop equivalent). Omnitome 

## 星数曲线

```mermaid
xychart-beta
    title "ayumu-ml/Omnitome 星数(近 18 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18"]
    y-axis "stars" 14 --> 71
    line [18, 23, 26, 30, 32, 44, 55, 56, 59, 60, 61, 62, 63, 64, 65, 66, 67, 67]
```

2026-11-19 18 → 2026-12-18 67（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `0b4a79c29571` · [字段定义](../../DATASET.md)*
