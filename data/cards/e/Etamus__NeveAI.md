# Etamus/NeveAI

⭐ 66 · Python · NOASSERTION · 推送 2026-12-02 · [GitHub](https://github.com/Etamus/NeveAI) · [官网](https://huggingface.co/NeveAI) · 个人维护

**隐私优先的本地 AI 编排平台，离线运行 LLM 与文档工具**

NeveAI 是一个完全离线运行的本地 AI 平台，整合 FastAPI 异步后端与 SvelteKit 5 前端，通过 llama.cpp 引擎支持 GGUF 模型推理，并经 CUDA/Vulkan 加速。功能包括流式对话、文档上传、ChromaDB 向量 RAG（BM25+语义混合检索、RapidOCR）、本地语音输入、图像生成（ComfyUI）、3D 模型、音乐与视频生成、Pyodide 代码执行、SearXNG 网页搜索、MCP 外部工具及 DOCX/XLSX/PPTX 文档生成。面向希望不依赖外部 API 与订阅、在本地使用 AI 的用户，主要面向 Windows，亦支持 macOS。安装通过 instalar.bat 一键完成，含 GPU 自动检测与依赖安装。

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

- 基于 llama.cpp 执行 GGUF 模型，安装器自动检测 GPU（NVIDIA CUDA / AMD HIP/Vulkan / CPU）
- ChromaDB 向量 RAG，BM25+语义混合检索，RapidOCR 处理扫描件
- 本地多模态生成：图像（Neve Image 2）、音乐（Neve-Step）、视频、3D 模型（Neve3D）
- 支持 MCP v1.26 外部工具协议与 Pyodide 浏览器端 Python 执行

## 适用场景

- 在本地离线运行 GGUF 模型进行对话与文档问答
- 建立本地知识库并做 RAG 检索
- 本地生成与编辑图像、音乐、视频
- 将 PDF/DOCX/图像等文件交给 LLM 处理并生成 Office 文档

## 场景标签

`图像生成` `视频生成` `文档问答` `RAG` · 领域:内容生成

## 证据(README 行号)

> L3: **NeveAI** é um ecossistema local de orquestração de IA privacy-first, desenvolvido para oferecer uma experiência de
> L16: |Inferência local|llama.cpp (binários baixados pelo instalador)|

## 星数曲线

```mermaid
xychart-beta
    title "Etamus/NeveAI 星数(近 6 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-12", "2026-11-23", "2026-11-27", "2026-12-07"]
    y-axis "stars" 64 --> 67
    line [66, 65, 66, 65, 66, 66]
```

2026-11-07 66 → 2026-12-07 66（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `12c4aed7dea5` · [字段定义](../../DATASET.md)*
