# Etamus/NeveAI

⭐ 72 · Python · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/Etamus/NeveAI) · [官网](https://huggingface.co/NeveAI) · 个人维护

**本地离线隐私优先的 LLM 运行平台：对话、文档与生成一体化**

本地运行的全离线 AI 工作台：FastAPI 异步后端加 SvelteKit 5 前端，通过 llama.cpp 执行 GGUF 模型，支持 CUDA/Vulkan 硬件加速。功能覆盖流式对话、ChromaDB 向量知识库（BM25+语义混合检索）、本地语音输入、本地图像/音乐/视频/3D 模型生成、Pyodide 浏览器端 Python 执行、SearXNG 无 key 联网搜索、MCP v1.26 外部工具接入。安装器自动检测 GPU、下载 llama.cpp 二进制并构建前端；主要面向 Windows，其次 macOS。仓库声明版权归作者所有，复制/再分发须保留署名。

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

- llama.cpp 驱动的本地 GGUF 推理，CUDA/Vulkan 硬件加速，模型面板动态加载
- ChromaDB 向量知识库，BM25+语义混合检索，本地 OCR 与嵌入
- 本地生成能力：图像（Neve Image 2/2.6）、音乐（Neve-Step）、视频、3D 打印模型
- MCP v1.26 外部工具协议与 SearXNG 无 key 网页搜索

## 适用场景

- 在无外网/不依赖云 API 的环境下与本地 LLM 对话
- 把 PDF/DOCX 等文档建成本地知识库做检索问答
- 本地生成与编辑图像、音乐、视频素材
- 通过 MCP 接入外部工具扩展工作台能力

## 场景标签

`聊天机器人` `文档问答` `图像生成` `OCR` · 领域:对话与助手

## 证据(README 行号)

> L3: **NeveAI** é um ecossistema local de orquestração de IA privacy-first, desenvolvido para oferecer uma experiência de
> L109: ### Chat & Modelos
> L137: - **Geração e edição de imagens local** com Neve Image 2 (ComfyUI isolado em 8 passos) e Neve Image 2.6 (maior qua

## 星数曲线

```mermaid
xychart-beta
    title "Etamus/NeveAI 星数(近 9 点)"
    x-axis ["2026-12-02", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 65 --> 73
    line [66, 67, 68, 69, 70, 69, 71, 72, 72]
```

2026-12-02 66 → 2026-12-31 72（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `5b108c40bd14` · [字段定义](../../DATASET.md)*
