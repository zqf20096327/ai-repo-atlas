# Bullobis/kevrai-omni

⭐ 19 · Python · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/Bullobis/kevrai-omni) · 个人维护 · 中文 README

**本地 AI 工作站：桌面端管理模型并本地生成 LLM/图像/视频/语音等**

Electron + 原生 JS 桌面应用，配合本地 Python FastAPI sidecar 负责模型目录、下载、引擎与推理。提供模型市场（多源搜索、断点续传）、llama.cpp/MNN/vLLM/ComfyUI 多引擎管理、多芯片硬件检测（NVIDIA/ROCm/昇腾）与模型推荐，支持 LLM 对话、TTS、ASR、图像/视频/3D 生成、超分、RAG 知识库与 Agent 助手，数据默认保存在本机。提供 Linux/macOS/Windows 安装包，也可从源码运行（Node.js 22+、Python 3.11+）。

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

- 模型市场支持 HuggingFace/魔搭/GitHub 多源搜索与国内镜像切换
- llama.cpp/MNN/vLLM/ComfyUI 多引擎按需下载与管理
- 硬件检测覆盖 NVIDIA/AMD ROCm/华为昇腾并据此推荐量化档
- 中英双语界面、WebDAV 备份与三平台安装包

## 适用场景

- 在无网络依赖的本地环境运行 LLM 对话与知识库问答
- 在 NVIDIA/AMD/昇腾不同硬件上自动检测并推荐可运行模型
- 本地进行文生图、文生视频、3D 模型与语音合成等生成任务
- 统一管理从各仓库下载的 GGUF/safetensors 模型文件

## 场景标签

`图像生成` `视频生成` `语音合成` `文档问答` · 领域:内容生成

## 证据(README 行号)

> L3: > **官网：** <https://kevrai.dpdns.org/> · <https://kevrai-omni.pages.dev/> · **当前源码版本：v4.19.8** · 一键本地 AI 工作站：LLM / TT
> L7: Kevrai Omni 是一个 **Electron + 原生 HTML/CSS/JS** 的桌面应用，搭配一个本地 Python（FastAPI）sidecar 负责模型目录、下载、引擎与推理。所有数据默认落在本机，不依赖远程服务
> L19: - **硬件检测与推荐**：自动探测 CPU / 内存 / 磁盘 / GPU（nvidia-smi / rocm-smi / npu-smi / system_profiler），据此推荐合适的模型与量化档。

## 星数曲线

```mermaid
xychart-beta
    title "Bullobis/kevrai-omni 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-18", "2026-12-19", "2026-12-31"]
    y-axis "stars" 16 --> 20
    line [18, 17, 18, 19, 19]
```

2026-12-02 18 → 2026-12-31 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `4b4461a718a3` · [字段定义](../../DATASET.md)*
