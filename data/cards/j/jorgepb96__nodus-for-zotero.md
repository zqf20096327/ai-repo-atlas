# jorgepb96/nodus-for-zotero

⭐ 3 · JavaScript · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/jorgepb96/nodus-for-zotero) · [官网](https://nodusresearch.com/zotero-plugin/) · 个人维护

**Zotero 插件：文献阅读、本地离线朗读、引文问答与翻译**

面向 Zotero 9/10/11 的开源插件，将 Zotero 扩展为研究工作台。核心机制包括带精确出处的文献问答（每条声明可跳转到原文段落）、本地运行的离线 TTS（Kokoro/Phonon/Pocket）、PDF/EPUB 布局保持翻译、基于 Tesseract/RapidOCR 的本机 OCR，以及阅读管理、注释中心、画布与学习卡片。AI 部分通过自带 API key 或本地模型（Ollama、LM Studio）接入，可选与 Nodus Research 联动共享模型与库。以 XPI 安装包分发。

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

- 带出处的文献问答：每条声明链接到原文段落并高亮，附证据核查环
- 本地离线 TTS（Kokoro/Phonon/Pocket），无使用限制，支持发音词典与播客生成
- 本机 OCR Center（Tesseract/RapidOCR，经 OCRmyPDF）为扫描 PDF 添加文本层
- 保留布局的 PDF/EPUB 翻译与海报/信息图生成

## 适用场景

- 在自己的文献库上做带引用溯源的问答与语义检索
- 离线把论文和电子书朗读成音频或生成播客
- 为扫描版 PDF 添加可检索文本层
- 翻译整篇论文并保留原文对照排版

## 场景标签

`科研工具` `文档问答` `语音合成` `OCR` · 领域:内容生成

## 证据(README 行号)

> L13: Nodus for Zotero is a free, open-source plugin that turns Zotero into a full research desk. Chat with your sources 
> L33: - **Chat with citations.** Ask about the open document, the selected items, a collection or the whole indexed libra
> L98: |AI models|Your own key (OpenAI, Anthropic, Google Gemini, OpenRouter and others) or a local model (Ollama, LM Stud

## 星数曲线

```mermaid
xychart-beta
    title "jorgepb96/nodus-for-zotero 星数(近 2 点)"
    x-axis ["2026-12-27", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-27 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `40768633d318` · [字段定义](../../DATASET.md)*
