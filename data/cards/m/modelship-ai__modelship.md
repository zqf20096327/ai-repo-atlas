# modelship-ai/modelship

⭐ 57 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/modelship-ai/modelship) · [官网](https://docs.model-ship.ai/) · 组织维护

**自托管 OpenAI 兼容推理网关：多模型共享 GPU 一站服务**

基于 Ray Serve 的自托管推理网关，提供 OpenAI 兼容的 /v1/responses、chat completions、embeddings、realtime 语音与图像生成端点。多模型可共享一块或多块 GPU（按模型分配 GPU 显存比例），后端支持 vLLM、llama.cpp、Diffusers、whisper.cpp、sherpa-onnx、stable-diffusion.cpp 共存部署；内置服务端 MCP 工具执行、跨副本共享的会话状态存储、模型集增量更新与蓝绿切换。提供 CUDA/Vulkan/Metal/CPU 多种镜像与 uv 安装途径，附带 Prometheus/Grafana 可观测性配置。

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

- OpenAI 兼容 /v1 端点覆盖文本、嵌入、转录、语音、图像生成
- 多后端（vLLM/llama.cpp/whisper.cpp 等 6 种）单集群共存，按模型分配 GPU 份额
- 服务端 MCP 工具调用与 require_approval 审批流
- 17/17 通过独立 Open Responses 合规测试套件

## 适用场景

- 为已有 OpenAI SDK 的 Agent 应用换成自有硬件后端
- 在自有 GPU 上跑实时语音助手（STT+LLM+TTS 流水线）
- 在同一网关上同时服务 RAG 嵌入、对话与图像生成模型
- 需要多模型蓝绿切换与零停机更新的推理集群

## 场景标签

`推理引擎` `图像生成` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L11: **Your agents already speak OpenAI. Give them a backend you own: `/v1/responses` for text, `/v1/realtime` for voice
> L13: Modelship serves the whole agentic surface — reasoning, tool calling, server-side conversation state, and MCP serve
> L21: - **A stack that fits the hardware you have.** Allocate GPU fractions per model (70% for the LLM, 5% for TTS), or r

## 星数曲线

```mermaid
xychart-beta
    title "modelship-ai/modelship 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-18", "2026-12-24"]
    y-axis "stars" 53 --> 58
    line [54, 55, 57, 57]
```

2026-11-25 54 → 2026-12-24 57（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `147506a2cf7e` · [字段定义](../../DATASET.md)*
