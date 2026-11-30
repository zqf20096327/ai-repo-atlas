# Etamus/NeveAI

⭐ 66 · Python · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/Etamus/NeveAI) · [官网](https://huggingface.co/NeveAI) · 个人维护

**本地离线 AI 工作台：对话、文档、语音、图像与代码执行**

面向希望在本地运行 AI 的 Windows 用户：通过 instalar.bat 一键安装，自动检测 GPU（NVIDIA/AMD/CPU）并下载对应 llama.cpp 二进制，部署 FastAPI 后端与 SvelteKit 5 前端，默认端口 8080。功能包括流式对话、GGUF 模型动态加载、基于 ChromaDB 的 RAG（BM25+语义混合检索、RapidOCR）、NeveDuplex 本地语音模式、本地图像/音乐/视频生成、Pyodide 浏览器内 Python 执行、SearXNG 网页搜索及 MCP v1.26 外部工具接入。llama.cpp 可独立更新，更新过程保留聊天与模型数据并支持回滚。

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

- 自动检测 GPU 并下载对应 llama.cpp 二进制，支持 CUDA/Vulkan 加速
- 本地 RAG：ChromaDB 向量库 + BM25/语义混合检索 + RapidOCR
- 本地语音模式 NeveDuplex，语音包可导入且音频不留存
- 本地图像（Neve Image 2/2.6）、音乐、视频生成与 Pyodide Python 执行

## 适用场景

- 无网络环境下在个人电脑上与本地大模型对话
- 把 PDF/DOCX 等文档导入本地知识库做检索问答
- 在本地生成图像、音乐、视频或 3D 打印模型
- 通过 MCP 接入外部工具自动化任务

## 场景标签

`图像生成` `视频生成` `RAG` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L3: **NeveAI** é um ecossistema local de orquestração de IA privacy-first, desenvolvido para oferecer uma experiência de
> L38: 1. **Detecta a GPU** — NVIDIA (identifica a série e configura CUDA), AMD (HIP/ROCm ou Vulkan) ou CPU
> L16: |Inferência local|llama.cpp (binários baixados pelo instalador)|

## 星数曲线

```mermaid
xychart-beta
    title "Etamus/NeveAI 星数(近 7 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-11-08", "2026-11-12", "2026-11-23", "2026-11-27", "2026-11-30"]
    y-axis "stars" 64 --> 67
    line [65, 66, 65, 66, 65, 66, 66]
```

2026-10-28 65 → 2026-11-30 66（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `23bb48ef4dbb` · [字段定义](../../DATASET.md)*
