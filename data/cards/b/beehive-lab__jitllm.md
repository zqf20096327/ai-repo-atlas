# beehive-lab/jitllm

⭐ 311 · Java · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/beehive-lab/jitllm) · [官网](https://beehive-lab.github.io/jitllm/) · 组织维护

**JVM 上的 LLM 推理与部署引擎，经 TornadoVM 运行于多种 GPU**

jitLLM 是面向 JVM 的 LLM 推理与服务引擎：Transformer 内核以 Java 编写，由 TornadoVM 在运行时 JIT 编译到 CUDA、OpenCL、HIP 或 Apple Metal，无需 JNI 或各 GPU 单独重编译。支持读取 GGUF 模型（F16 至 4-bit），提供 CLI、OpenAI 兼容 HTTP 服务（流式、连续批处理、Prometheus 指标），并可作为 LangChain4j、Quarkus、Spring AI 的接入组件。需 JDK 21+ 与装有厂商驱动的 GPU；AMD HIP 路径需另建 TornadoVM SDK。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Java Transformer 内核经 TornadoVM JIT 编译至 CUDA/OpenCL/HIP/Metal
- OpenAI 兼容 HTTP 服务：流式、连续批处理、Prometheus 指标
- 内置负载生成器 jitllm bench serve，报告吞吐与 TTFT/TPOT 等指标
- 提供 LangChain4j 官方 provider 与 Spring Boot starter

## 适用场景

- 在 JVM 技术栈中本地部署 GGUF 模型并提供 OpenAI 兼容 API
- 同一 Java 应用在不同厂商 GPU 上运行推理
- 对 OpenAI 兼容推理服务做吞吐与延迟基准测试
- 将本地模型接入 LangChain4j 或 Spring AI 应用

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L16: ### Think vLLM — but pure Java, and it runs on **any** GPU.
> L18: **jitLLM** is a JVM-native LLM inference and serving engine. You write and ship plain Java; **TornadoVM** JIT-compi
> L30: - ⚡ **Built to serve.** OpenAI-compatible HTTP server (`jitllm serve`) with streaming, batched prefill on tensor co

## 星数曲线

```mermaid
xychart-beta
    title "beehive-lab/jitllm 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-06", "2026-12-17", "2026-12-18", "2026-12-23", "2026-12-24"]
    y-axis "stars" 296 --> 312
    line [297, 304, 305, 306, 305, 308, 309, 310, 311]
```

2026-11-25 297 → 2026-12-24 311（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `f1b20f265dd2` · [字段定义](../../DATASET.md)*
