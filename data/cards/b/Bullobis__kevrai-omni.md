# Bullobis/kevrai-omni

⭐ 19 · Python · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/Bullobis/kevrai-omni) · 个人维护 · 中文 README

**给消费者的一键本地多模态 AI 工作站：下载模型即可离线生成**

Electron + 原生 JS 桌面应用，搭配本地 Python（FastAPI）sidecar 负责模型目录、下载、引擎与推理；数据默认落在本机，不依赖远程服务即可运行已下载模型。功能覆盖模型市场（多源搜索、断点下载）、llama.cpp/MNN/vLLM 等引擎的按需下载管理、多芯片硬件检测（nvidia-smi/rocm-smi/npu-smi）并推荐模型与量化档；产出能力包括 LLM 对话、文生视频（LTX-2.5）、图像生成（ComfyUI）、3D、TTS、ASR、超分、本地 RAG 知识库与 Agent 助手。提供三平台安装包，也可从源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型市场支持 HuggingFace/魔搭/GitHub 多源搜索与国内镜像切换
- llama.cpp + MNN 双引擎，llama.cpp/MNN/vLLM/SGLang/Ollama/MLX 多后端对话
- 自动探测 NVIDIA/AMD ROCm/NPU 硬件并推荐模型与量化档
- 覆盖 LLM/TTS/ASR/图像/视频/3D/音乐/超分/音源分离的本地生成能力

## 适用场景

- 在本地离线运行 LLM 对话、语音转写与语音合成
- 不用写代码就下载模型并生成图像、视频与 3D 资产
- 导入本地文档建知识库做 RAG 问答
- 多模型对比回答与本地 Agent 技能编排

## 场景标签

`图像生成` `视频生成` `语音合成` `RAG` · 领域:内容生成

## 证据(README 行号)

> L7: Kevrai Omni 是一个 **Electron + 原生 HTML/CSS/JS** 的桌面应用，搭配一个本地 Python（FastAPI）sidecar 负责模型目录、下载、引擎与推理。所有数据默认落在本机，不依赖远程服务
> L17: - **AI 引擎管理**：llama.cpp 等引擎按需下载、安装 / 卸载 / 检查更新，已装自动跳过。
> L20: - **LLM 对话**：llama.cpp / MNN / vLLM / SGLang / Ollama / MLX 多后端，支持流式输出、参数预设与多模型对比回答。

## 星数曲线

```mermaid
xychart-beta
    title "Bullobis/kevrai-omni 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-12-03", "2026-12-18", "2026-12-19", "2026-12-23"]
    y-axis "stars" 16 --> 20
    line [18, 17, 18, 19, 19]
```

2026-11-24 18 → 2026-12-23 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `fb67f1ea14bb` · [字段定义](../../DATASET.md)*
