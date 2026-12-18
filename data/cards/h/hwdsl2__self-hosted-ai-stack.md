# hwdsl2/self-hosted-ai-stack

⭐ 185 · Shell · MIT · 推送 2026-12-13 · [GitHub](https://github.com/hwdsl2/self-hosted-ai-stack) · [官网](https://selfhostedaistack.com) · 个人维护

**Docker Compose 一键部署本地 AI 服务栈（LLM/语音/文档/MCP）**

以 Docker Compose 编排的自托管 AI 服务栈，包含本地 LLM 运行（Ollama）、聊天界面（AnythingLLM）、AI 网关（LiteLLM）、向量嵌入、Whisper 语音转录、Kokoro TTS、MCP 工具与 Docling 文档解析共九个服务。首次启动自动配置，AnythingLLM 默认密码保护，API 服务自动生成密钥；提供八种轻量子栈（最低约 4.5 GB 内存）、可选 Caddy HTTPS 覆盖层、NVIDIA CUDA GPU 加速与 Podman 运行说明。需 Linux 服务器与 Docker。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 九个服务一键编排：本地 LLM、聊天 UI、AI 网关、嵌入、STT/TTS、MCP 工具、文档解析
- 八种预配置轻量子栈（chat-ui、rag-pipeline、voice-pipeline 等）按需组合
- 默认安全：自动密码保护与 API 密钥自动生成，可选 Caddy HTTPS 覆盖层
- 支持 NVIDIA CUDA GPU 加速、linux/amd64 与 arm64 双架构及 Podman 运行

## 适用场景

- 在内网服务器上自托管一套本地大模型问答系统
- 搭建语音输入输出或文档问答（RAG）流水线
- 给 AI 编码代理提供本地模型端点与 MCP 工具接入

## 场景标签

`模型网关` `聊天机器人` `语音合成` `文档问答` · 领域:Agent 开发

## 证据(README 行号)

> L11: Run local AI models, chat with your documents, transcribe audio, and connect MCP tools with Docker Compose. Optiona
> L33: |**GatewayCrate (LiteLLM)**|AI gateway with Admin UI — routes requests to InferCrate and 100+ providers|`4000`|
> L55: docker compose up -d

## 星数曲线

```mermaid
xychart-beta
    title "hwdsl2/self-hosted-ai-stack 星数(近 7 点)"
    x-axis ["2026-11-19", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-13", "2026-12-18"]
    y-axis "stars" 179 --> 186
    line [180, 181, 182, 183, 184, 185, 185]
```

2026-11-19 180 → 2026-12-18 185（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `265f270453e1` · [字段定义](../../DATASET.md)*
