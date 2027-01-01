# qxoticai/qxotic

⭐ 231 · Java · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/qxoticai/qxotic) · [官网](https://qxotic.ai) · 组织维护

**JVM 上的本地 AI 推理栈：纯 Java 运行聊天/语音/嵌入**

面向 JVM 开发者的本地 AI 完整开源栈，包含推理引擎 jinfer（聊天、视觉、音频、嵌入、重排、文本转语音）、纯 Java 分词器 toknroll、量化矩阵内核 jam、张量引擎 jota 及 GGUF/Safetensors 读写模块。支持 LangChain4j 与 Spring AI 集成，提供 OpenAI 兼容服务器、CLI 与 C/Python 绑定，CPU 路径含 Vector API 回退与可选 Metal 内核，可构建 GraalVM Native Image。无需 Python、ONNX 或外部服务，Apache 2.0 许可，构建需 JDK 25 与 Maven。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 端到端 JVM 进程内推理：聊天/视觉/音频/嵌入/重排/TTS，无 sidecar 服务或 IPC
- LangChain4j 与 Spring AI 一级集成，提供 OpenAI 兼容服务器及 C/Python 绑定
- 纯 Java Vector API 回退，可选手写 CPU 与 Metal 内核
- 支持 GraalVM Native Image 自包含二进制，毫秒级启动

## 适用场景

- 在 Java 应用中内嵌本地 LLM 聊天与嵌入能力
- 启动 OpenAI 兼容服务器供任意 OpenAI 客户端调用
- 通过 ffmpeg 管道做麦克风实时语音转录
- 构建低占用、快速启动的 GraalVM 原生 AI 二进制

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L25: Quixotic AI provides a complete, open stack for local AI on the JVM.
> L33: - **Drop-in integrations.** First-class providers for LangChain4j and Spring AI, an OpenAI-compatible server, and C
> L41: |`jinfer`|Inference engine|Chat, vision, audio, embeddings, reranking, decisions and text-to-speech|

## 星数曲线

```mermaid
xychart-beta
    title "qxoticai/qxotic 星数(近 16 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 202 --> 233
    line [204, 205, 212, 213, 215, 217, 219, 220, 221, 222, 225, 227, 228, 229, 231, 231]
```

2026-12-03 204 → 2027-01-01 231（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `f78d108293ac` · [字段定义](../../DATASET.md)*
