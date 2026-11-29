# Etamus/NeveAI

⭐ 66 · Python · NOASSERTION · 推送 2026-11-25 · [GitHub](https://github.com/Etamus/NeveAI) · [官网](https://huggingface.co/NeveAI) · 个人维护

**本地优先隐私 AI 生态平台：离线运行 LLM 与文档、语音、图像等工具**

NeveAI 是一个本地运行的 AI 编排生态，围绕 FastAPI 后端与 SvelteKit 5 界面构建，使用 llama.cpp 引擎运行 GGUF 模型并支持 CUDA/Vulkan 加速。功能覆盖流式对话、RAG 知识库（ChromaDB、BM25+语义检索、OCR）、本地语音模式（NeveDuplex）、本地图像生成与编辑、Python 代码执行（Pyodide）、文档工具输出 DOCX/XLSX/PPTX，以及 MCP 外部工具接入。安装器自动检测 GPU 并下载 llama.cpp 二进制；主要为 Windows 设计，Linux/macOS 需适配；许可证要求保留作者署名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- llama.cpp 引擎本地运行 GGUF 模型，支持 CUDA/Vulkan 硬件加速
- RAG 知识库：ChromaDB 向量检索 + BM25 混合搜索 + RapidOCR
- 本地语音模式 NeveDuplex 与本地图像生成（Neve Image 2/2.8）
- MCP v1.26 外部工具接入与 Pyodide 浏览器内 Python 执行

## 适用场景

- 在本地离线与 LLM 对话并处理文档
- 构建本地知识库做 PDF/扫描件问答
- 本地生成和编辑图像、音乐与视频
- 通过 MCP 接入外部工具扩展能力

## 场景标签

`RAG` `文档问答` `图像生成` `OCR` · 领域:内容生成

## 证据(README 行号)

> L3: **NeveAI** é um ecossistema local de orquestração de IA privacy-first, desenvolvido para oferecer uma experiência de
> L16: |Inferência local|llama.cpp (binários baixados pelo instalador)|
> L148: - **Geração e edição de imagens local** com Neve Image 2 (ComfyUI isolado em 8 passos) e Neve Image 2.8 (maior qua

## 星数曲线

```mermaid
xychart-beta
    title "Etamus/NeveAI 星数(近 7 点)"
    x-axis ["2026-10-27", "2026-10-29", "2026-11-08", "2026-11-12", "2026-11-23", "2026-11-27", "2026-11-29"]
    y-axis "stars" 64 --> 67
    line [65, 66, 65, 66, 65, 66, 66]
```

2026-10-27 65 → 2026-11-29 66（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `ee061b0f2cc4` · [字段定义](../../DATASET.md)*
