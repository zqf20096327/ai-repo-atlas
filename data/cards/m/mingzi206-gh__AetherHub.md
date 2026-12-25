# mingzi206-gh/AetherHub

⭐ 62 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/mingzi206-gh/AetherHub) · [官网](https://github.com/mingzi206-gh/AetherHub/releases) · 个人维护 · 中文 README

**跨平台 AI 算力编排与统一推理网关：纳管多引擎与云 GPU**

开源的算力编排与统一推理网关：将本机 GPU、SSH Linux 机器及多家云端 GPU（AMD Radeon Cloud、ModelScope、Colab、Kaggle）统一纳管，通过 llama.cpp、Strata、vLLM 等可插拔引擎部署开源模型，对上提供 OpenAI Chat/Responses、Anthropic Messages、Embeddings/Rerank/Images/Audio 及本地 Stdio MCP 全兼容接口。支持 Windows 桌面端、Linux 无头服务与 Docker 三种形态，非本机监听强制管理员口令鉴权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多引擎矩阵：llama.cpp（GGUF/VLM/Embed/Rerank）、Strata（MoE 分层卸载）、vLLM（Day-0 Safetensors）、Diffusers/ComfyUI、Faster-Whisper/Kokoro
- 统一 /v1 网关：OpenAI chat/completions、/v1/responses 与 Anthropic /v1/messages + count_tokens 全兼容
- 本地 Stdio MCP Server（8 个原子算力/部署工具），付费云卡熔断与递归脱敏
- 多算力协同：AMD Radeon Cloud 余量探测与排队重排、Colab 多账号池、本机 CUDA/ROCm/Ollama、SSH Linux GPU

## 适用场景

- 自建推理网关给 Claude Code、Codex CLI、Cursor 等 Agent 提供统一 /v1 接口
- 集中管理多个云端免费/付费 GPU 算力池并自动部署开源模型
- 本机 GGUF 模型一键解析、部署并通过 MCP 查询算力

## 场景标签

`推理引擎` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: **AetherHub** 是一个跨平台开源 AI 算力编排与统一推理网关（Apache-2.0）：把本机 GPU、自有 SSH Linux 机器以及多家云端 GPU（AMD Radeon Cloud、魔搭 ModelScope、G
> L24: - **多引擎矩阵**：`llama.cpp`（任意 GGUF / VLM / Embed / Rerank）、`Strata`（前沿 MoE 分层卸载与 MTP 投机解码）、`vLLM`（Day-0 Safetensors + 
> L30:  - 同时兼容 **OpenAI `/v1/chat/completions`**、**OpenAI `/v1/responses`**（Codex CLI 原生协议）与 **Anthropic `/v1/messages` + 

## 星数曲线

```mermaid
xychart-beta
    title "mingzi206-gh/AetherHub 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 1 --> 67
    line [6, 62]
```

2026-12-24 6 → 2026-12-25 62（+56）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `9da7d7f3f2cd` · [字段定义](../../DATASET.md)*
