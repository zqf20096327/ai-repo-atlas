# DA3M0/Cheetah

⭐ 66 · Rust · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/DA3M0/Cheetah) · 个人维护

**给开发者和 Agent 场景的本地 LLM 推理引擎与 API 网关**

用 Rust 和 C 编写的本地语言模型推理工具，提供 CLI 聊天与 OpenAI 兼容 API 网关两种形态。核心机制包括 Ant 分层内存（按张量在 VRAM/RAM/Disk 间调度真实页）、双后端（原生 CPU 与可选 Vulkan GPU）、Safetensors 权重输入与自描述 prepared 模型格式（cheetah init 转换，不支持 GGUF）。内置 MCP 双向支持（serve 内置 MCP server，CLI 可作为 MCP client 进入 agentic loop）。构建需 Rust 工具链、C 编译器与 Git，Linux/macOS/WSL2 可用，无预编译安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容 /v1/chat/completions 端点，支持 SSE 流式、tool calls 与 API keys
- Ant 分层内存：按页在 VRAM/RAM/Disk 间调度张量驻留
- CPU 与 Vulkan 双后端，支持 Qwen2/Qwen3/Llama/Gemma/Mistral/Mixtral/Phi 架构
- MCP 双向支持：serve 内置 MCP server，CLI 亦可作 MCP client

## 适用场景

- 在本地机器上运行小参数量 LLM 进行聊天推理
- 为本地 Agent 提供 OpenAI 兼容的推理后端
- 通过 Vulkan 在有 GPU 的设备上运行推理并控制 VRAM 占用

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **Cheetah** is a local language-model CLI and OpenAI-compatible API gateway, written in Rust and C. It runs Safetens
> L10: |🔌 **OpenAI-compatible API**|`/v1/chat/completions` with SSE streaming, tool calls, API keys|
> L11: |🧰 **MCP, both directions**|**Server**: built into `cheetah serve` — the model is exposed at `POST /mcp` for any MC

## 星数曲线

```mermaid
xychart-beta
    title "DA3M0/Cheetah 星数(近 14 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-06", "2026-12-09", "2026-12-13", "2026-12-15"]
    y-axis "stars" 5 --> 71
    line [10, 19, 20, 21, 22, 53, 61, 60, 61, 62, 63, 64, 66, 66]
```

2026-11-19 10 → 2026-12-15 66（+56）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `36bd3a463f91` · [字段定义](../../DATASET.md)*
