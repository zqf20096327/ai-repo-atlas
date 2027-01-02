# ProjectArgus-cc/libargus.cc

⭐ 21 · Java · MIT · 推送 2026-12-09 · [GitHub](https://github.com/ProjectArgus-cc/libargus.cc) · [官网](https://projectargus.cc) · 组织维护

**Java 17+/Android/C++ 进程内多模态 AI 推理运行时**

构建在 llama.cpp、GGML 与 whisper.cpp 之上的本地推理运行时，通过 C ABI 提供统一接口，并给出两种 Java 绑定：JDK 22+ 的 Panama FFM 与 JDK 17+/Android 的 JNI。支持运行 GGUF 大模型、生成嵌入、处理图像与视频、Whisper 语音转写与语音合成，无需独立 Python 推理服务。另提供 LangChain4j 1.23.0 集成模块与 Spring Boot 示例；预编译原生库覆盖 Linux/Windows/macOS 的 CPU、CUDA、ROCm、Vulkan、Metal 后端，也可用 CMake 从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双 Java 绑定：Panama FFM（JDK 22+）与 JNI（JDK 17+/Android）功能对称
- 统一多模态推理：GGUF LLM、嵌入、视觉/视频、Whisper ASR、TTS
- 进程内 LangChain4j ChatModel/EmbeddingModel/AudioTranscriptionModel/TTS 接口
- 预编译原生 SPI 分类器覆盖 CPU/CUDA/ROCm/Vulkan/Metal 后端

## 适用场景

- 在 Spring Boot 服务中进程内运行本地 GGUF 模型而无需 Python 侧车
- Android 应用内嵌 LLM、语音识别与视觉推理
- 用 LangChain4j 接口做本地 RAG 嵌入与流式对话

## 场景标签

`推理引擎` `RAG` `语音识别` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L13: libargus is a high-performance native inference runtime built on established engines including `llama.cpp`, GGML, a
> L23: Built directly on top of **GGML**, **llama.cpp (`libmtmd`)**, and **whisper.cpp**, `libargus` provides a strict, th
> L29: |**`cc.projectargus:libargus-langchain4j`**|**JDK 17+ / 22+ & Android** (`--release 17`)|In-Process LangChain4j `1.

## 星数曲线

```mermaid
xychart-beta
    title "ProjectArgus-cc/libargus.cc 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-30", "2027-01-02"]
    y-axis "stars" 19 --> 22
    line [20, 21, 21]
```

2026-12-04 20 → 2027-01-02 21（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `0d7ceaa37991` · [字段定义](../../DATASET.md)*
