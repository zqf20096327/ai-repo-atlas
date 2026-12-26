# mingzi206-gh/AetherHub

⭐ 94 · Python · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/mingzi206-gh/AetherHub) · [官网](https://github.com/mingzi206-gh/AetherHub/releases) · 个人维护 · 中文 README

**给 Agent 与开发者的统一推理网关与多算力模型部署编排器**

跨平台 AI 算力编排与统一推理网关：将本机 GPU、自有 SSH Linux 机器及多家云端 GPU 平台统一纳管，通过 llama.cpp、Strata、vLLM 等可插拔引擎部署开源模型，对上提供 OpenAI Chat/Responses、Anthropic Messages、Embeddings/Rerank/ Images/Videos/Audio 接口及本地 Stdio MCP Server。支持 Windows 桌面端、Linux 无头服务与 Docker 三种形态；云平台接入采用官方令牌/OAuth 免 Cookie 通道，非本机监听强制启用管理员口令鉴权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一网关兼容 OpenAI /v1/chat/completions、/v1/responses 与 Anthropic /v1/messages 协议
- 多引擎矩阵：llama.cpp、Strata、vLLM、Diffusers/ComfyUI、Faster-Whisper/Kokoro
- 纳管 AMD Radeon Cloud、魔搭 ModelScope、Google Colab、Kaggle 多算力平台，含配额探测与熔断停扣费
- 零依赖本地 Stdio MCP Server，供 Claude Code、Codex CLI 等 Agent 查询算力与部署

## 适用场景

- 让 Claude Code/Codex CLI 等 Agent 通过本地 /v1 网关调用自部署模型
- 统一管理本机与多个云端 GPU 平台上的模型部署
- 为团队提供统一的 OpenAI/Anthropic 兼容推理入口

## 场景标签

`推理引擎` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: **AetherHub** 是一个跨平台开源 AI 算力编排与统一推理网关（Apache-2.0）：把本机 GPU、自有 SSH Linux 机器以及多家云端 GPU（AMD Radeon Cloud、魔搭 ModelScope、G
> L29: - **为 AI Agent 而生的 `/v1` 网关**：

## 星数曲线

```mermaid
xychart-beta
    title "mingzi206-gh/AetherHub 星数(近 3 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 0 --> 102
    line [6, 62, 94]
```

2026-12-24 6 → 2026-12-26 94（+88）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `39fa0ff4139f` · [字段定义](../../DATASET.md)*
