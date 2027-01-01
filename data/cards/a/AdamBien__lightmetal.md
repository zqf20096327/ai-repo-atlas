# AdamBien/lightmetal

⭐ 56 · Java · MIT · 推送 2026-12-25 · [GitHub](https://github.com/AdamBien/lightmetal) · 个人维护

**Apple Silicon 上零依赖 Java 单 JAR 的本地 LLM 推理运行时**

以单个 Java 25 可执行 JAR 通过 Foreign Function & Memory API 绑定 Metal 版 libllama.dylib，在 Apple Silicon 上运行 Mistral/Gemma/Nemotron/Mellum 架构的 GGUF 模型。提供一次性 CLI 生成、Anthropic 兼容 /v1/messages 与 OpenAI 兼容 /v1/chat/completions HTTP 服务（含流式与 tool_calls），可服务 Strands Decider v2 决策模型并经 SPI 嵌入 JVM 宿主进程。前置要求 Java 25+ 与 brew 安装的 llama.cpp；请求串行处理。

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

- 零依赖单 JAR，经 FFM API 绑定 Metal 版 libllama.dylib 推理 GGUF 模型
- 同时暴露 Anthropic /v1/messages 与 OpenAI /v1/chat/completions 兼容端点
- 支持 Strands Decider v2：一次前向返回选项概率的决策服务与浏览器控制台
- 通过 java.util.ServiceLoader SPI 三种接口嵌入任意 JVM 宿主

## 适用场景

- 在 Mac 上离线运行 GGUF 模型并给支持 OpenAI 协议的工具当后端
- 本地部署 Strands Decider 决策模型为 agent 提供分类/评分
- 在 Java 进程内嵌本地聊天与决策模型能力

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: GPU LLM inference on Apple Silicon from a single Java 25 executable JAR with
> L71: `-serve` starts an Anthropic-compatible `POST /v1/messages` endpoint instead of
> L99: `POST /v1/chat/completions` and `GET /v1/models` (aliased as

## 星数曲线

```mermaid
xychart-beta
    title "AdamBien/lightmetal 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-16", "2027-01-01"]
    y-axis "stars" 54 --> 57
    line [55, 56, 56]
```

2026-12-03 55 → 2027-01-01 56（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `fedd217728d4` · [字段定义](../../DATASET.md)*
