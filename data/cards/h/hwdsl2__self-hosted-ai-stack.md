# hwdsl2/self-hosted-ai-stack

⭐ 187 · Shell · MIT · 推送 2026-12-13 · [GitHub](https://github.com/hwdsl2/self-hosted-ai-stack) · [官网](https://selfhostedaistack.com) · 个人维护 · 中文 README

**Docker Compose 一键部署的自托管本地 AI 服务栈**

以 Docker Compose 编排的多容器 AI 基础设施：Ollama 运行本地 LLM，AnythingLLM 提供带密码保护的网页聊天，LiteLLM 网关（GatewayCrate）路由请求至本地模型和 100+ 外部提供商，另含嵌入（Hugging Face TEI）、语音转录（Whisper）、TTS（Kokoro）、文档解析（Docling）与 MCP 工具服务（MCPHub）。服务首次启动自动配置、自动生成 API key，支持 Caddy HTTPS 覆盖层、NVIDIA CUDA GPU 加速、8 种轻量子栈组合及 Podman 运行方式。要求 Linux 服务器与至少 8 GB 内存。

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

- docker compose up 一条命令部署含 LLM/聊天/RAG/语音/MCP 的完整栈
- LiteLLM 网关路由本地模型与 100+ 外部提供商，带 Admin UI 与密钥管理
- 8 种预配置轻量子栈（chat-ui、voice-pipeline、rag-pipeline 等，最低约 4.5 GB 内存）
- NVIDIA CUDA 加速（linux/amd64）与 Podman 兼容运行

## 适用场景

- 在自己服务器上搭建本地化的 ChatGPT 式聊天与文档问答
- 用 Whisper 转录会议音频并用本地 LLM 处理
- 为 goose 等 AI agent 提供 MCP 工具与模型网关
- 按需组合轻量栈实现 RAG 或语音对话管线

## 场景标签

`聊天机器人` `文档问答` `RAG` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L11: Run local AI models, chat with your documents, transcribe audio, and connect MCP tools with Docker Compose. Optiona
> L33: |**GatewayCrate (LiteLLM)**|AI gateway with Admin UI — routes requests to InferCrate and 100+ providers|`4000`|
> L54: # Clone the repository to get the compose files

## 星数曲线

```mermaid
xychart-beta
    title "hwdsl2/self-hosted-ai-stack 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-13", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 182 --> 188
    line [183, 184, 185, 186, 187, 187]
```

2026-12-04 183 → 2027-01-02 187（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `4c1accfe9a99` · [字段定义](../../DATASET.md)*
