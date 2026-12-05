# hwdsl2/self-hosted-ai-stack

⭐ 184 · Shell · MIT · 推送 2026-12-01 · [GitHub](https://github.com/hwdsl2/self-hosted-ai-stack) · [官网](https://selfhostedaistack.com) · 个人维护

**Docker Compose 一键部署本地 AI 服务栈：聊天/语音/文档/RAG/MCP**

用 Docker Compose 编排的一套自托管 AI 服务栈：Ollama 运行本地 LLM，AnythingLLM 提供带密码保护的网页聊天，LiteLLM 网关路由请求并管理密钥与用量，另含向量嵌入、Whisper 语音转写（含实时）、Kokoro 语音合成、Docling 文档解析与 MCP 工具服务。首次启动自动配置、自动生成密钥；提供 8 个预配置轻量栈（内存 4.5-6.5 GB）、可选 Caddy HTTPS、NVIDIA CUDA 加速与 Podman 运行方式，面向在 Linux 服务器上自行部署的用户。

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

- 一键 docker compose 部署含 LLM、聊天 UI、网关、嵌入、转写、TTS、文档解析、MCP 工具的完整栈
- 零配置自动初始化：AnythingLLM 密码保护、API 服务自动生成密钥
- 8 个预配置轻量子栈（内存低至约 4.5 GB）按场景组合服务
- 可选 NVIDIA CUDA 加速、Caddy HTTPS、Podman 支持

## 适用场景

- 在本地或云 Linux 服务器搭建私有 LLM 聊天界面
- 搭语音输入/输出对话流水线
- 搭文档解析加语义搜索的 RAG 问答环境
- 为 goose 等编码 agent 提供本地模型与 MCP 工具接入点

## 场景标签

`聊天机器人` `语音 Agent` `RAG` `文档解析` · 领域:对话与助手

## 证据(README 行号)

> L11: Run local AI models, chat with your documents, transcribe audio, and connect MCP tools with Docker Compose. Optiona
> L33: |**GatewayCrate (LiteLLM)**|AI gateway with Admin UI — routes requests to InferCrate and 100+ providers|`4000`|
> L45: - A Linux server (local or cloud) with Docker installed

## 星数曲线

```mermaid
xychart-beta
    title "hwdsl2/self-hosted-ai-stack 星数(近 12 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-05"]
    y-axis "stars" 169 --> 185
    line [173, 170, 177, 178, 179, 180, 179, 180, 181, 182, 183, 184]
```

2026-11-02 173 → 2026-12-05 184（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `c01b436bff05` · [字段定义](../../DATASET.md)*
