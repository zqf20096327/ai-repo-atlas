# shakfu/cyllama

⭐ 36 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/shakfu/cyllama) · [官网](https://shakfu.github.io/cyllama/) · 个人维护

**本地 AI 推理 Python 库：封装 llama/whisper/stable-diffusion.cpp**

以 Cython 直接编译封装三个 C/C++ 推理库并提供统一高层 Python API 与 CLI：llama.cpp 负责文本生成、聊天、嵌入与 TTS，whisper.cpp 负责语音转录与翻译，stable-diffusion.cpp 负责图像与视频生成。附带 RAG 管线（多种向量库后端）、Agent 框架（ReAct/工作流/MCP 客户端）与 OpenAI 兼容服务器。无运行时依赖，Python 3.12+，CPU 版开箱即用，GPU 需安装对应变体包并自备主机驱动与运行时。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零运行时依赖：pip install cyllama 不安装其他包
- 文本生成/语音转录/图像视频生成三库统一 API 与 CLI
- GPU 后端以独立 PyPI 包分发：CUDA/ROCm/SYCL/Vulkan/Metal
- 内置 RAG 管线与 Agent 框架（工具、工作流、MCP 客户端）

## 适用场景

- 在本地以 Python 调用 LLM、语音转录与图像生成
- 为本地模型搭建 RAG 检索问答管线
- 通过 OpenAI 兼容服务器对外提供本地推理服务
- 构建带工具调用与工作流的本地 Agent

## 场景标签

`推理引擎` `RAG` `语音识别` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: cyllama is a batteries-included Python library for local AI inference. It has no runtime dependencies and wraps thre
> L11: Compiled Cython wrappers call each library directly. A high-level Python API covers all three.
> L106: - OpenAI-compatible servers: `EmbeddedServer` (cpp-httplib) and `PythonServer` serve chat completions, streaming a

## 星数曲线

```mermaid
xychart-beta
    title "shakfu/cyllama 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-12-10", "2026-12-21"]
    y-axis "stars" 34 --> 37
    line [35, 36, 36]
```

2026-11-22 35 → 2026-12-21 36（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `a2e06fb7933e` · [字段定义](../../DATASET.md)*
