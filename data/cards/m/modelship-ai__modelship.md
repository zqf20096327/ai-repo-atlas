# modelship-ai/modelship

⭐ 55 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/modelship-ai/modelship) · [官网](https://docs.model-ship.ai/) · 组织维护

**自托管 OpenAI 兼容推理网关：多模型共享 GPU，统一 /v1**

基于 Ray Serve 的自托管推理网关，提供 OpenAI 兼容的 /v1 接口，覆盖 Responses API、chat completions、embeddings、语音转写/合成、图像生成与实时 WebSocket。会话状态由共享存储（Ray actor 或 Redis）保存，副本可横向扩展；每个模型作为隔离的 Ray Serve 部署，按 GPU 比例分配显存或纯 CPU 运行，模型集变更通过蓝绿切换实现零重启。面向需要自控硬件运行 agent 后端的开发者。通过 Docker 镜像或 mship CLI 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 OpenAI 兼容 /v1 覆盖 chat、embeddings、STT、TTS、图像生成与实时 API
- 服务端 MCP 工具执行，网关自动发现、调用工具并循环
- 六种推理后端（vLLM、llama.cpp、Diffusers、whisper.cpp、sherpa-onnx、stable-diffusion.cpp）共存于一部署
- 按模型分配 GPU 显存比例，支持 CUDA/Vulkan/Metal/CPU 多硬件路径

## 适用场景

- 为 agent 应用替换 OpenAI base URL，改用自有硬件的后端
- 在一张 GPU 上按显存比例同时部署 LLM 与 TTS/图像模型
- 需要服务端 MCP 工具调用与持久会话状态的自托管推理
- 多节点 GPU/CPU 集群统一网关与 Prometheus/Grafana 监控

## 场景标签

`推理引擎` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L13: Modelship serves the whole agentic surface — reasoning, tool calling, server-side conversation state, and MCP serve
> L111: Each model runs as an isolated Ray Serve deployment with its own lifecycle, health checks, and resource budget. Si
> L19: - **A stack that fits the hardware you have.** Allocate GPU fractions per model (70% for the LLM, 5% for TTS), or r

## 星数曲线

```mermaid
xychart-beta
    title "modelship-ai/modelship 星数(近 5 点)"
    x-axis ["2026-11-07", "2026-11-13", "2026-11-16", "2026-11-26", "2026-12-07"]
    y-axis "stars" 53 --> 56
    line [54, 55, 54, 55, 55]
```

2026-11-07 54 → 2026-12-07 55（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `ddf3f1083854` · [字段定义](../../DATASET.md)*
