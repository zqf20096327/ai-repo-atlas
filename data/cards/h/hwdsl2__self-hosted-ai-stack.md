# hwdsl2/self-hosted-ai-stack

⭐ 183 · Shell · MIT · 推送 2026-12-01 · [GitHub](https://github.com/hwdsl2/self-hosted-ai-stack) · [官网](https://selfhostedaistack.com) · 个人维护

**Docker Compose 一键部署自托管本地 AI 服务栈（LLM/语音/RAG/MCP）**

以 Docker Compose 编排的自托管 AI 服务栈，聚合 Ollama（本地 LLM）、LiteLLM 网关、AnythingLLM 聊天界面、Hugging Face TEI 嵌入、Whisper 语音转写、Kokoro TTS、Docling 文档解析与 MCPHub 工具服务。服务首启自动配置，AnythingLLM 默认密码保护，API 服务自动生成密钥；提供 8 个轻量子栈（最低约 4.5 GB 内存）、可选 Caddy HTTPS 覆盖层、NVIDIA CUDA compose 文件与 Podman 运行方式，并附带 goose 接入指南与 stack-check.sh 健康检查。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一键 docker compose up 部署含 LLM、聊天、嵌入、转写、TTS、文档解析与 MCP 工具的完整栈
- 8 个预配置轻量子栈（chat-ui、rag-pipeline、voice-chat 等，最低约 4.5 GB）
- 服务自动配置：密码保护与 API 密钥自动生成，附 stack-check.sh 健康检查
- 支持 NVIDIA CUDA GPU 加速、多架构（amd64/arm64）与 Podman 运行

## 适用场景

- 在内网服务器上部署本地 LLM 聊天与文档问答服务
- 搭建语音转写→LLM→语音合成的语音对话流水线
- 用预配置子栈快速起一个最小本地 ChatGPT 替代界面
- 为 goose 等 agent 客户端提供本地模型与 MCP 工具端点

## 场景标签

`聊天机器人` `文档问答` `RAG` `推理引擎` · 领域:对话与助手

## 证据(README 行号)

> L11: Run local AI models, chat with your documents, transcribe audio, and connect MCP tools with Docker Compose. Optiona
> L33: |**GatewayCrate (LiteLLM)**|AI gateway with Admin UI — routes requests to InferCrate and 100+ providers|`4000`|
> L53: git clone https://github.com/hwdsl2/self-hosted-ai-stack

## 星数曲线

```mermaid
xychart-beta
    title "hwdsl2/self-hosted-ai-stack 星数(近 12 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 169 --> 184
    line [173, 170, 177, 178, 179, 180, 179, 180, 181, 182, 183, 183]
```

2026-11-01 173 → 2026-12-04 183（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `52b6f56a241d` · [字段定义](../../DATASET.md)*
