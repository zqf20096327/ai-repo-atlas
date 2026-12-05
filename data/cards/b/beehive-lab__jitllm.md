# beehive-lab/jitllm

⭐ 306 · Java · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/beehive-lab/jitllm) · [官网](https://beehive-lab.github.io/jitllm/) · 组织维护

**JVM 上的 GPU LLM 推理与服务引擎，纯 Java 实现**

基于 TornadoVM 的 JVM 原生 LLM 推理与服务引擎：Transformer 内核以 Java 编写，运行时 JIT 编译到 CUDA/OpenCL/Metal，后端自动检测并可切换。读取 GGUF 模型（F16 至 4-bit），支持多 GPU 分层拆分、cuBLAS/cuDNN/MLX 库调用与 NCCL 传输。提供 CLI（run/chat/serve/bench）与 Java API，serve 暴露 OpenAI 兼容 HTTP 接口，并作为 LangChain4j 的模型提供者和 Quarkus LangChain4j 推理引擎。需 JDK 21 或 22+ 与 GPU 厂商驱动。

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

- TornadoVM JIT 编译 Java 内核到 CUDA、OpenCL、Metal，无需 JNI 与各 GPU 原生重编译
- OpenAI 兼容 HTTP 服务（/v1/chat/completions 等，含流式与实验性 continuous-batching）
- 支持 20+ 模型家族的 GGUF，包括 Qwen、Llama 3、GLM、DeepSeek-R1-Distill 等
- 模型可按层拆分到多个 GPU，NCCL 或 host 传输

## 适用场景

- 在 Java 服务中嵌入本地 LLM 推理而不引入第二套原生工具链
- 同一 jar 在 NVIDIA、Intel、AMD、Apple Silicon GPU 上运行推理
- 为 LangChain4j/Quarkus 应用提供本地模型提供者
- 用 bench 命令输出 llama-bench 风格的 pp/tg 表

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L16: **jitLLM** is a JVM-native LLM inference and serving engine. You write and ship plain Java; **TornadoVM** JIT-compi
> L20: Serve it behind an **OpenAI-compatible API**, embed it in **LangChain4j** or **Quarkus**, or run it from the CLI in
> L27: - 🔌 **Drop-in for the Java AI stack.** Official LangChain4j model provider and Quarkus LangChain4j inference engine

## 星数曲线

```mermaid
xychart-beta
    title "beehive-lab/jitllm 星数(近 9 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-16", "2026-11-19", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-05"]
    y-axis "stars" 289 --> 307
    line [292, 290, 295, 296, 297, 304, 305, 306, 306]
```

2026-11-02 292 → 2026-12-05 306（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `0d6c8e463746` · [字段定义](../../DATASET.md)*
