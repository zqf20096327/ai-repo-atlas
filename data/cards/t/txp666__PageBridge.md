# txp666/PageBridge

⭐ 21 · Python · AGPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/txp666/PageBridge) · [官网](https://pagebridge.modusignal.cn/) · 个人维护 · 中文 README

**Mac/Win 原生 PDF 翻译阅读与 AI 问答工作区**

面向需要阅读外文 PDF 的用户，提供文档库管理、保留原版式的整篇翻译、原文/译文对照视图、译文与双语 PDF 导出、批注，以及带页码引用的文档 AI 问答；另可经 OpenAlex 与 Sci-Hub 检索并导入文献。解析由 MinerU 在本机完成（CPU/ONNX，无需独显），翻译走本机 Ollama 或 OpenAI 兼容 API，应用自身不附带语言模型。阅读与批注不需要配置模型；Mac 包为 ad-hoc 签名，Windows 无 Authenticode 签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MinerU 本机解析生成保留原版式的阅读稿，可导出译文/双语 PDF
- 翻译支持本机 Ollama 或 OpenAI 兼容 API，内置九个领域术语表
- 文档助手回答附页码引用，可按文档/页/选文提问
- OpenAlex 搜索与 Sci-Hub/公开来源文献获取，DOI 直接导入

## 适用场景

- 翻译并对照阅读英文论文、手册、合同等 PDF
- 给论文批量生成双语 PDF 用于存档或分享
- 对文档内容提问并获得可核对的页码引用
- 按 DOI 检索并下载文献导入文档库

## 场景标签

`科研工具` `文档问答` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L5: **Mac 与 Windows 原生 PDF 阅读、翻译工作区。** 整理文档、保留排版翻译、原译文对照、导出译文 PDF、批注和 AI 问答，也能搜索文献并打开全文。
> L7: 适用于手册、报告、教材、合同和论文等 PDF。Mac 使用 SwiftUI / AppKit / PDFKit，Windows 使用 WinUI 3。由 MinerU 在本机解析并生成原页版式阅读稿，可导出为译文 PDF 和双语 P
> L56: - **文档助手：** 独立选择已配置的模型，按文档、当前页、选文或自由提问；回答附可核对的页码引用，可保存为笔记。

## 星数曲线

```mermaid
xychart-beta
    title "txp666/PageBridge 星数(近 7 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-27", "2026-12-04", "2026-12-05", "2026-12-18", "2026-12-20"]
    y-axis "stars" 15 --> 22
    line [17, 16, 17, 18, 20, 21, 21]
```

2026-11-21 17 → 2026-12-20 21（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `a9afb8a5f2a5` · [字段定义](../../DATASET.md)*
