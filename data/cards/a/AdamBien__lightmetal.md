# AdamBien/lightmetal

⭐ 56 · Java · MIT · 推送 2026-12-13 · [GitHub](https://github.com/AdamBien/lightmetal) · 个人维护

**零依赖单 JAR 在 Apple Silicon 上跑 Metal LLM 推理**

单个 Java 25 可执行 JAR，通过 Foreign Function & Memory API 绑定 Metal 版 libllama.dylib，在 Apple Silicon GPU 上运行 Mistral/Gemma/Nemotron/Mellum 架构的 GGUF 模型。支持一次性生成、Anthropic 兼容 /v1/messages 与 OpenAI 兼容 /v1/chat/completions 端点（含流式与 tool_calls）、Strands Decider 决策模型服务、浏览器控制台及 Java SPI 进程内嵌入。需 Java 25+ 与 brew 安装的 llama.cpp，请求串行处理（上下文非线程安全）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 JAR 零依赖，通过 FFM API 直接调用 Metal 版 libllama.dylib
- 同时提供 Anthropic /v1/messages 与 OpenAI /v1/chat/completions 兼容端点（SSE 流式、tool_calls）
- 支持 Strands Decider v2 决策模型：单次前向返回各选项概率，附 JVM 内 lmconvert 转换器
- 三个 SPI provider（文本补全/聊天/决策）可嵌入宿主应用，无需编译期依赖

## 适用场景

- 在 Mac 上用 Java 程序本地运行 GGUF 模型推理
- 给支持 OpenAI 协议的客户端（Continue/Aider/Open WebUI 等）切换到本地推理后端
- 在 agent 流程中嵌入本地决策模型做选项概率判定

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: GPU LLM inference on Apple Silicon from a single Java 25 executable JAR with
> L71: `-serve` starts an Anthropic-compatible `POST /v1/messages` endpoint instead of
> L96: For tools that speak the OpenAI Chat Completions protocol (Continue, Aider,

## 星数曲线

```mermaid
xychart-beta
    title "AdamBien/lightmetal 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-16", "2026-12-22"]
    y-axis "stars" 54 --> 57
    line [55, 56, 56]
```

2026-11-23 55 → 2026-12-22 56（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `49d6b1ea8d20` · [字段定义](../../DATASET.md)*
