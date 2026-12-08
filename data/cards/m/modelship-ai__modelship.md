# modelship-ai/modelship

⭐ 55 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/modelship-ai/modelship) · [官网](https://docs.model-ship.ai/) · 组织维护

**自托管 OpenAI 兼容推理网关：多模型共享 GPU，服务 agent 应用**

基于 Ray Serve 的自托管推理网关，提供 OpenAI 兼容 /v1 端点：chat、Responses API、embeddings、语音转写/合成、图像生成与实时 WebSocket。支持 vLLM、llama.cpp、Diffusers、whisper.cpp 等六个后端，每个模型作为独立 Ray Serve 部署运行，可按比例分配 GPU 显存或纯 CPU 运行；会话状态存于共享 Ray actor 或 Redis，支持蓝绿切换、增量热重载与多网关共存。面向需要在自有硬件上运行 agent 后端的开发者。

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

- OpenAI 兼容 /v1 统一端点：chat、responses、embeddings、语音、图像、realtime
- 六个推理后端（vLLM/llama.cpp/Diffusers/whisper.cpp/stable-diffusion.cpp/sherpa-onnx）共存于一个部署
- 按模型分配 GPU 显存比例，支持 CPU-only、Vulkan 与 Metal
- 服务端 MCP 工具执行；通过 Open Responses 合规套件 17/17 测试

## 适用场景

- 为 agent 应用提供自有硬件上的 OpenAI 兼容后端
- 单一网关同时服务 LLM、RAG embeddings、语音与图像模型
- 多节点 GPU/CPU 集群上管理多模型部署与伸缩

## 场景标签

`推理引擎` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L11: **Your agents already speak OpenAI. Give them a `/v1/responses` backend you own.**
> L13: Modelship serves the whole agentic surface — reasoning, tool calling, server-side conversation state, and MCP serve
> L19: - **A stack that fits the hardware you have.** Allocate GPU fractions per model (70% for the LLM, 5% for TTS), or r

## 星数曲线

```mermaid
xychart-beta
    title "modelship-ai/modelship 星数(近 5 点)"
    x-axis ["2026-11-08", "2026-11-13", "2026-11-16", "2026-11-26", "2026-12-08"]
    y-axis "stars" 53 --> 56
    line [54, 55, 54, 55, 55]
```

2026-11-08 54 → 2026-12-08 55（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `239d324e0613` · [字段定义](../../DATASET.md)*
