# modelship-ai/modelship

⭐ 58 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/modelship-ai/modelship) · [官网](https://docs.model-ship.ai/) · 组织维护

**自托管 OpenAI 兼容推理网关：多模型共享 GPU 供 Agent 调用**

基于 Ray Serve 的自托管推理网关，提供 OpenAI 兼容的 /v1 接口（Responses、chat completions、embeddings、realtime 语音），面向需要自有推理后端的 Agent 应用开发者。核心机制：每个模型作为独立 Ray Serve 部署，可按 GPU 分数或纯 CPU 分配资源；支持 vLLM、llama.cpp、Diffusers、whisper.cpp、sherpa-onnx、stable-diffusion.cpp 六种后端共存在一个部署中；服务端执行 MCP 工具调用，会话状态存于 Ray actor 或 Redis；模型集变更支持蓝绿切换与热更新。实时语音为实验性功能。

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

- OpenAI 兼容 /v1 端点覆盖文本、语音、embedding、图像生成，通过独立 Open Responses 一致性套件 17/17 测试
- 六种推理后端（vLLM/llama.cpp/Diffusers/whisper.cpp/sherpa-onnx/stable-diffusion.cpp）共存于单集群
- 按模型分配 GPU 分数或纯 CPU 运行，跨 NVIDIA/AMD/Intel GPU 与 Apple Silicon
- 服务端 MCP 工具执行与服务端会话状态（previous_response_id）

## 适用场景

- 为已有的 OpenAI 客户端 Agent 换成自托管后端，只改 base URL
- 在自有 GPU/CPU 硬件上同时服务聊天、RAG embedding、语音与图像模型
- 搭建使用自托管语音模型的 Realtime 语音助手
- 在网关侧配置 MCP 服务器并按需审批工具调用

## 场景标签

`推理引擎` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L11: **Your agents already speak OpenAI. Give them a backend you own: `/v1/responses` for text, `/v1/realtime` for voice
> L21: - **A stack that fits the hardware you have.** Allocate GPU fractions per model (70% for the LLM, 5% for TTS), or r
> L129: Each model runs as an isolated Ray Serve deployment with its own lifecycle, health checks, and resource budget. Si

## 星数曲线

```mermaid
xychart-beta
    title "modelship-ai/modelship 星数(近 4 点)"
    x-axis ["2026-11-29", "2026-12-18", "2026-12-27", "2026-12-28"]
    y-axis "stars" 54 --> 59
    line [55, 57, 58, 58]
```

2026-11-29 55 → 2026-12-28 58（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `cd29794a22c4` · [字段定义](../../DATASET.md)*
