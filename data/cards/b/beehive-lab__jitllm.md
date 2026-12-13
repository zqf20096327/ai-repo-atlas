# beehive-lab/jitllm

⭐ 305 · Java · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/beehive-lab/jitllm) · [官网](https://beehive-lab.github.io/jitllm/) · 组织维护

**给 JVM/Java 开发者提供 GPU 上 LLM 推理与服务引擎**

纯 Java 的 JVM 原生 LLM 推理与服务引擎，通过 TornadoVM 在运行时把 transformer 内核 JIT 编译到 CUDA、OpenCL、HIP、Metal 后端，同一 jar 可在 NVIDIA、Intel、AMD、Apple Silicon 上运行。读取 GGUF 模型文件，支持 F16 至 4-bit 量化，提供 CLI（run/chat/serve/bench/pull）、Java API、OpenAI 兼容 HTTP 服务、LangChain4j 模型提供者与 Spring AI starter。需 JDK 21+ 与对应 GPU 厂商驱动；HIP 后端需自行构建的 TornadoVM SDK。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- TornadoVM JIT 编译内核到 CUDA/OpenCL/HIP/Metal，无需 JNI 与原生重建
- OpenAI 兼容 HTTP 服务，支持流式、连续批处理与多 GPU 分层拆分
- 官方 LangChain4j 模型提供者与 Spring AI Spring Boot starter
- 支持 Qwen、Gemma、GLM、Llama、Mistral、Phi-3、DeepSeek-R1-Distill 等 20+ 模型家族

## 适用场景

- 在 Java 应用中嵌入本地 GPU 推理能力
- 通过 OpenAI 兼容 API 在 JVM 技术栈内服务 LLM
- 同一模型跨 NVIDIA/AMD/Apple GPU 部署
- 用 CLI 对 GGUF 模型做基准测试与终端对话

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L18: **jitLLM** is a JVM-native LLM inference and serving engine. You write and ship plain Java; **TornadoVM** JIT-compi
> L29: - 🔌 **Drop-in for the Java AI stack.** Official LangChain4j model provider and Quarkus LangChain4j inference engine

## 星数曲线

```mermaid
xychart-beta
    title "beehive-lab/jitllm 星数(近 8 点)"
    x-axis ["2026-11-14", "2026-11-16", "2026-11-19", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-06", "2026-12-13"]
    y-axis "stars" 294 --> 307
    line [295, 296, 297, 304, 305, 306, 305, 305]
```

2026-11-14 295 → 2026-12-13 305（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `1a62ce03166e` · [字段定义](../../DATASET.md)*
