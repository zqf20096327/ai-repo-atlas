# DA3M0/Cheetah

⭐ 62 · Rust · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/DA3M0/Cheetah) · 个人维护

**本地 LLM 推理引擎：CLI 与 OpenAI 兼容 API 网关，面向 Agent 与边缘场景**

用 Rust 与 C 编写的本地推理引擎，运行 Safetensors decoder 模型，提供 CLI 聊天与 OpenAI 兼容的 /v1/chat/completions 端点（SSE 流式、tool calls、API keys）。核心机制包括 Ant 分层内存（按页在 VRAM/RAM/Disk 间调度张量常驻）、原生 CPU 后端（mmap BF16 权重、AVX2、int8 KV cache、LRU KV-prefix 缓存）与可选 Vulkan GPU 后端；内置 MCP server 与 client，支持 agentic 循环调用 MCP 工具。不支持 GGUF；需从源码编译，Windows 走 WSL2。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Ant 分层内存：按 tensor 页级管理 VRAM/RAM/Disk 常驻
- OpenAI 兼容 API 与双向 MCP（serve 内置 MCP server，CLI 可作 MCP client）
- 原生 CPU 后端 + 可选 Vulkan GPU 后端，支持 F32/F16/BF16/Q8/Q4 精度
- 声明式模型注册表，覆盖 Qwen2/Qwen3/Llama/Gemma/Mistral/Mixtral/Phi

## 适用场景

- 在无网络的本地环境运行小型模型做推理
- 为本地 Agent 提供 OpenAI 兼容端点或 MCP 服务
- 在 VRAM 有限的设备上通过分层内存运行较大模型

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: **Cheetah** is a local language-model CLI and OpenAI-compatible API gateway, written in Rust and C. It runs Safetens
> L10: |🔌 **OpenAI-compatible API**|`/v1/chat/completions` with SSE streaming, tool calls, API keys|
> L11: |🧰 **MCP, both directions**|**Server**: built into `cheetah serve` — the model is exposed at `POST /mcp` for any MC

## 星数曲线

```mermaid
xychart-beta
    title "DA3M0/Cheetah 星数(近 11 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-03"]
    y-axis "stars" 5 --> 67
    line [10, 19, 20, 21, 22, 53, 61, 60, 61, 62, 62]
```

2026-11-19 10 → 2026-12-03 62（+52）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `2ad0c55020eb` · [字段定义](../../DATASET.md)*
