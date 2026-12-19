# DA3M0/Cheetah

⭐ 66 · Rust · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/DA3M0/Cheetah) · 个人维护

**Rust 编写的本地 LLM 推理引擎，提供 CLI 与 OpenAI 兼容 API 网关**

以 CLI 和 OpenAI 兼容 API 网关形式运行的本地推理引擎，使用 Rust 与 C 编写，运行 Safetensors 解码器模型，支持 CPU（AVX2、mmap BF16 权重）与 Vulkan 双后端，核心机制为 Ant 分层内存——按张量粒度管理 VRAM/RAM/Disk 驻留页面。提供 /v1/chat/completions（SSE 流式、工具调用、API key）、双向 MCP（serve 内置 MCP server，--mcp-config 接入外部 MCP 工具）、声明式模型注册表与 int8/int4 运行时量化。不支持 GGUF，需用 cheetah init 将 Hugging Face 模型转换为 prepared 目录；Windows 原生 Vulkan 后端尚未经设备验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Ant 分层内存按张量管理 VRAM/RAM/Disk 驻留，0.5B 模型可近乎全驻磁盘运行
- OpenAI 兼容 /v1/chat/completions，支持 SSE 流式、工具调用与 API key
- 双向 MCP：serve 内置 MCP server，同时可作 MCP client 在 agentic loop 中调用外部工具
- CPU/Vulkan 双后端，支持 int8 KV cache、int4/Q8 运行时量化与图像输入（image feature, LLaVA-OneVision）

## 适用场景

- 在没有云 API 的本地环境运行 Qwen/Llama/Gemma 等模型对话
- 作为 OpenAI 兼容端点为 Agent 应用提供本地推理后端
- 通过 MCP 协议把模型接入现有 MCP agent 生态
- 在低显存/内存的边缘设备上用分层内存运行小模型

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: **Cheetah** is a local language-model CLI and OpenAI-compatible API gateway, written in Rust and C. It runs Safetens
> L11: |🔌 **OpenAI-compatible API**|`/v1/chat/completions` with SSE streaming, tool calls, API keys|
> L12: |🧰 **MCP, both directions**|**Server**: built into `cheetah serve` — the model is exposed at `POST /mcp` for any MC

## 星数曲线

```mermaid
xychart-beta
    title "DA3M0/Cheetah 星数(近 13 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-06", "2026-12-09", "2026-12-13", "2026-12-19"]
    y-axis "stars" 15 --> 70
    line [19, 20, 21, 22, 53, 61, 60, 61, 62, 63, 64, 66, 66]
```

2026-11-20 19 → 2026-12-19 66（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `8bffc41763db` · [字段定义](../../DATASET.md)*
