# Bullobis/kevrai-omni

⭐ 19 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/Bullobis/kevrai-omni) · 个人维护 · 中文 README

**给普通用户的一键本地 AI 工作站：下载模型并本地生成文本/图像/视频/语音**

Electron + 原生 JS 桌面应用，搭配本地 Python（FastAPI）sidecar 管理模型目录、下载与推理引擎，数据默认落在本机。功能覆盖模型市场（多源搜索、断点续传）、GGUF/safetensors 本地模型导入、llama.cpp/MNN/vLLM 等多引擎接入，以及 LLM 对话、TTS、ASR、文生图/视频、3D 生成、超分辨率、音乐生成、本地 RAG 知识库与 Agent 助手。提供 Linux/macOS/Windows 安装包，发行包内置 Python 运行时，不需预装 Python；从源码运行需 Node.js 22+ 与 Python 3.11+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型市场：跨 HuggingFace/魔搭/GitHub 多源搜索与国内镜像切换
- 多引擎接入：llama.cpp / MNN / vLLM / SGLang / ComfyUI 等
- 硬件检测与模型/量化档推荐（nvidia-smi / rocm-smi / npu-smi）
- LLM/TTS/图像/视频/3D/超分/ASR 多模态本地生成

## 适用场景

- 在本地电脑离线运行大模型对话与文生图/视频
- 统一下载、收藏、管理 GGUF 与 safetensors 模型
- 本地文档导入做 RAG 问答
- 无 GPU 时按硬件检测结果选合适的模型量化档

## 场景标签

`图像生成` `视频生成` `语音合成` `RAG` · 领域:内容生成

## 证据(README 行号)

> L3: > **官网：** <https://kevrai.dpdns.org/> · <https://kevrai-omni.pages.dev/> · **当前源码版本：v4.19.7** · 一键本地 AI 工作站：LLM / TT
> L7: Kevrai Omni 是一个 **Electron + 原生 HTML/CSS/JS** 的桌面应用，搭配一个本地 Python（FastAPI）sidecar 负责模型目录、下载、引擎与推理。所有数据默认落在本机，不依赖远程服务
> L20: - **LLM 对话**：llama.cpp / MNN / vLLM / SGLang / Ollama / MLX 多后端，支持流式输出、参数预设与多模型对比回答。

## 星数曲线

```mermaid
xychart-beta
    title "Bullobis/kevrai-omni 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-12-03", "2026-12-18", "2026-12-19", "2026-12-25"]
    y-axis "stars" 16 --> 20
    line [18, 17, 18, 19, 19]
```

2026-11-26 18 → 2026-12-25 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `1c0994448c40` · [字段定义](../../DATASET.md)*
