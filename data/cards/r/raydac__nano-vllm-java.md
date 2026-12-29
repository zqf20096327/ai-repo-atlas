# raydac/nano-vllm-java

⭐ 13 · Java · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/raydac/nano-vllm-java) · 个人维护

**纯 Java 21+ 的 CPU 端 LLM 推理引擎库**

以 Maven 依赖形式发布的 Java 推理引擎：在 JVM 内加载本地模型文件并推理，无需 Python 进程、CUDA 或 PyTorch，仅 CPU 运行，不做训练。支持聊天、Java 函数工具调用、句向量、语音转写与合成、语言识别、图像检测/分割/深度估计，以及基于标签概率的决策接口（Jev）。模型格式接受 Hugging Face safetensors、.gguf 与 ONNX；单一 LLM 实例同一时刻只处理一个调用，并发需共享已加载的 LlmModel。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- JVM 内推理，无 Python/CUDA/PyTorch 依赖
- 支持工具调用、RAG、嵌入、Whisper 转写、Piper 合成、YOLO26 检测等多种调用
- 接受 safetensors、.gguf、ONNX、fastText 等模型文件
- Jev 接口基于下一 token 概率返回选项及各选项概率

## 适用场景

- 在纯 Java 后端中本地运行 Qwen3/Llama 等模型做对话与工具调用
- 为 Java 应用加入句子向量、语音转写与合成能力
- 用 CPU 环境运行 YOLO26 做图像检测与深度估计
- 对固定选项问题用 Jev 返回概率化决策结果

## 场景标签

`推理引擎` `语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L10: A Java library that loads a model you already have and runs it on the CPU. The call stays in the JVM: no Python pro
> L27: Attach `com.igormaznitsa:nano-vllm-java:1.5.0` on JDK 21+. The calls start at Calls. Every other sample is under Sa
> L49: `LlmModelFactory.make(path)` accepts a Hugging Face folder, a `.gguf` file, a YOLO26 `*.onnx`, or a fastText `*.bin

## 星数曲线

```mermaid
xychart-beta
    title "raydac/nano-vllm-java 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-25", "2026-12-29"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-11-30 12 → 2026-12-29 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `31a31866d1b6` · [字段定义](../../DATASET.md)*
