# modelship-ai/modelship

⭐ 57 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/modelship-ai/modelship) · [官网](https://docs.model-ship.ai/) · 组织维护

**自托管 OpenAI 兼容推理网关：多模型共享 GPU 统一服务**

基于 Ray Serve 的自托管推理网关，以 OpenAI 兼容的 /v1 端点提供推理、工具调用、嵌入、语音转写、TTS 与图像生成，服务端管理会话状态并可代为调用 MCP 服务器。每个模型作为独立 Ray Serve 部署运行，可按比例分配 GPU 显存或在 CPU 上运行；模型集合支持增量变更与逐模型蓝绿切换，网关可水平扩展而无需分片用户。通过独立 Open Responses 合规套件测试 /v1/responses，README 报告 17/17 通过。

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

- OpenAI 兼容 /v1 统一提供 chat、嵌入、STT、TTS 与图像生成端点
- 六种推理后端（vLLM、llama.cpp、stable-diffusion.cpp、Diffusers、whisper.cpp、sherpa-onnx）在同一部署共存
- 每模型独立部署与 GPU 显存比例分配，支持 CPU-only 与 NVIDIA/AMD/Intel GPU、Apple Silicon
- 服务端 MCP 工具执行、会话状态存储与 Prometheus/OpenTelemetry 可观测性

## 适用场景

- 让现有 OpenAI 兼容 agent 只改 base URL 即可运行在自有硬件上
- 在同一套 GPU 集群上同时服务 LLM、嵌入、语音与图像模型
- 为实时语音应用自建 STT+LLM+TTS 流水线
- 需要服务端工具调用与会话状态的自托管 agent 后端

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L11: **Your agents already speak OpenAI. Give them a backend you own: `/v1/responses` for text, `/v1/realtime` for voice
> L13: Modelship serves the whole agentic surface — reasoning, tool calling, server-side conversation state, and MCP serve
> L129: Each model runs as an isolated Ray Serve deployment with its own lifecycle, health checks, and resource budget. Si

## 星数曲线

```mermaid
xychart-beta
    title "modelship-ai/modelship 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-11-26", "2026-12-18", "2026-12-19"]
    y-axis "stars" 53 --> 58
    line [54, 55, 57, 57]
```

2026-11-20 54 → 2026-12-19 57（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `6a5e28d7bb62` · [字段定义](../../DATASET.md)*
