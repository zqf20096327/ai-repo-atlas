# modelship-ai/modelship

⭐ 58 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/modelship-ai/modelship) · [官网](https://docs.model-ship.ai/) · 组织维护

**自托管 OpenAI 兼容推理网关：多模型共享 GPU 统一服务**

基于 Ray Serve 的自托管推理网关，提供 OpenAI 兼容的 /v1 接口，覆盖 Responses API、chat、embeddings、语音转写/合成、图像生成与实验性 realtime 语音会话。每个模型作为独立 Ray Serve 部署运行，支持按模型分配 GPU 分数或纯 CPU 运行；会话状态存于共享 store（默认 Ray actor，可选 Redis）以支持网关横向扩展；支持服务端 MCP 工具调用、模型集增量变更与蓝绿切换。对 Open Responses 合规套件报告 17/17 通过。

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

- 六种推理后端共存：vLLM、llama.cpp、stable-diffusion.cpp、Diffusers、sherpa-onnx、whisper.cpp
- OpenAI 兼容单端点覆盖文本、嵌入、语音与图像多模态
- 按模型 GPU 分数分配与纯 CPU 运行，多模型共享硬件
- 服务端 MCP 工具执行与推理内容解析为一等 reasoning 输出

## 适用场景

- 为已有 OpenAI SDK 的 agent 应用替换为自托管后端
- 在同一集群同时服务聊天、RAG 嵌入与图像生成模型
- 在自有硬件上搭建实时语音助手管线
- 多网关共享一个 Ray 集群并各自挂载不同模型集

## 场景标签

`推理引擎` `模型网关` `图像生成` `语音识别` · 领域:Agent 开发

## 证据(README 行号)

> L11: **Your agents already speak OpenAI. Give them a backend you own: `/v1/responses` for text, `/v1/realtime` for voice
> L13: Modelship serves the whole agentic surface — reasoning, tool calling, server-side conversation state, and MCP serve
> L127:  Modelship architecture: an agent app calls Modelship over HTTP; one Ray Serve HTTP proxy on port 8000 fronts any 

## 星数曲线

```mermaid
xychart-beta
    title "modelship-ai/modelship 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-18", "2026-12-26"]
    y-axis "stars" 54 --> 58
    line [55, 57, 57]
```

2026-11-27 55 → 2026-12-26 57（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `22dfc56e026c` · [字段定义](../../DATASET.md)*
