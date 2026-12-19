# beehive-lab/jitllm

⭐ 309 · Java · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/beehive-lab/jitllm) · [官网](https://beehive-lab.github.io/jitllm/) · 组织维护

**JVM 上的 LLM 推理与服务引擎，经 TornadoVM 运行于多种 GPU**

jitLLM 是一个 JVM 原生的 LLM 推理与服务引擎：transformer 内核以纯 Java 编写，由 TornadoVM 在运行时 JIT 编译到 CUDA、OpenCL、HIP 或 Apple Metal，后端自动检测并可切换。读取 GGUF 模型文件，支持 Qwen、Gemma、GLM、Llama、DeepSeek-R1-Distill 等多个模型家族及多 GPU 拆分。提供 OpenAI 兼容的 HTTP 服务（含流式与 Prometheus 指标）、CLI（run/chat/serve/bench）以及 Maven/Gradle 依赖与 LangChain4j、Quarkus、Spring AI 集成。运行需要 JDK 21+ 和装有厂商驱动的 GPU。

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

- 通过 TornadoVM 将 Java 内核 JIT 编译到 CUDA/OpenCL/HIP/Metal，同一 jar 可在 NVIDIA、Intel、AMD、Apple Silicon 上运行
- 提供 OpenAI 兼容的 HTTP 服务器（jitllm serve），含流式输出与 Prometheus 指标
- 官方 LangChain4j 模型提供者、Quarkus 推理引擎与 Spring AI starter
- jitllm bench serve 负载生成器，输出吞吐量与 TTFT/TPOT 等指标

## 适用场景

- 在 Java 技术栈中嵌入本地 LLM 推理能力
- 用 OpenAI 兼容 API 在 GPU 上部署开源模型服务
- 在无 CUDA C 工具链的开发环境中构建 GPU 加速推理
- 对 OpenAI 兼容服务器做负载与延迟基准测试

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L18: **jitLLM** is a JVM-native LLM inference and serving engine. You write and ship plain Java; **TornadoVM** JIT-compi
> L22: Serve it behind an **OpenAI-compatible API**, embed it in **LangChain4j**, **Quarkus** or **Spring AI**, or run it 
> L30: - ⚡ **Built to serve.** OpenAI-compatible HTTP server (`jitllm serve`) with streaming, batched prefill on tensor co

## 星数曲线

```mermaid
xychart-beta
    title "beehive-lab/jitllm 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-06", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 296 --> 310
    line [297, 304, 305, 306, 305, 308, 309, 309]
```

2026-11-20 297 → 2026-12-19 309（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `31952d485518` · [字段定义](../../DATASET.md)*
