# shakfu/cyllama

⭐ 36 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/shakfu/cyllama) · [官网](https://shakfu.github.io/cyllama/) · 个人维护

**本地 AI 推理 Python 库：封装 llama/whisper/stable-diffusion.cpp**

基于 .cpp 推理栈的无依赖 Cython 绑定库，提供高级 Python API 与统一 CLI。文本生成、嵌入、TTS 走 llama.cpp，语音识别走 whisper.cpp，图像/视频生成走 stable-diffusion.cpp；另含 RAG 管线（多向量存储、混合检索、重排）与 Agent 模块（工具、工作流、MCP 客户端）。默认 pip 安装即含 CPU/Metal 后端，GPU 变体为独立 PyPI 包，需 Python 3.12+；源码构建须先编译三个上游 .cpp 库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单包封装三个 .cpp 推理引擎，跨模态：文本/语音/图像视频
- 内置 RAG 管线与 Agent 运行时（ReAct、DAG 工作流、MCP 客户端）
- 提供 Metal/CUDA/ROCm/Vulkan/SYCL 多后端 PyPI 轮子
- 零运行时依赖，可选集成（向量库、PDF 解析、LangChain）懒加载

## 适用场景

- 本地运行文本生成、语音转录、图像生成的 Python 应用
- 构建端到端本地 RAG 问答流程
- 通过 OpenAI 兼容接口在进程内提供模型服务
- 训练后部署 GGUF 模型并估算 GPU 层数

## 场景标签

`推理引擎` `RAG` `语音识别` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: cyllama is a no-dependencies Python library for local AI inference built on the `.cpp` inference stack:
> L5: - **llama.cpp** - Text generation, chat, embeddings, and text-to-speech
> L129: pip install cyllama

## 星数曲线

```mermaid
xychart-beta
    title "shakfu/cyllama 星数(近 3 点)"
    x-axis ["2026-11-12", "2026-12-10", "2026-12-11"]
    y-axis "stars" 34 --> 37
    line [35, 36, 36]
```

2026-11-12 35 → 2026-12-11 36（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `0585b15fe6cf` · [字段定义](../../DATASET.md)*
