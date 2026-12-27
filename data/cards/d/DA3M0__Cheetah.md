# DA3M0/Cheetah

⭐ 66 · Rust · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/DA3M0/Cheetah) · 个人维护

**本地 LLM 推理引擎与 OpenAI 兼容网关，面向 Agent 与边缘场景**

用 Rust 与 C 编写的本地语言模型 CLI 和 OpenAI 兼容 API 网关，运行 Safetensors 解码器模型。核心机制包括 Ant 分层记忆（按 tensor 在 VRAM/RAM/Disk 间做页级驻留）、双后端（原生 CPU 后端 mmap 加载 BF16 权重、AVX2 内核；Vulkan 后端），以及声明式模型注册表。提供 /v1/chat/completions（SSE 流式、tool calls、API key）、双向 MCP 支持、JSON 结构化输出与图像输入（需 image feature）。不支持 GGUF，需先用 cheetah init 转换为 prepared 目录；Windows 暂无安装器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- Ant 分层记忆：按 tensor 的 VRAM/RAM/Disk 页级驻留控制
- CPU 与 Vulkan 双后端，int8 KV cache 与分块 prefill
- OpenAI 兼容 /v1/chat/completions：SSE 流式、tool calls、JSON mode
- 双向 MCP：serve 内置 MCP server，CLI 可挂载 MCP 工具

## 适用场景

- 在本地为 Agent 提供 OpenAI 兼容的推理端点
- 在显存/内存有限的边缘设备上分层加载模型推理
- 通过 MCP 协议把本地模型接入工具调用循环

## 场景标签

`推理引擎` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Cheetah** is a local language-model CLI and OpenAI-compatible API gateway, written in Rust and C. It runs Safetens
> L11: |🔌 **OpenAI-compatible API**|`/v1/chat/completions` with SSE streaming, tool calls, API keys|
> L12: |🧰 **MCP, both directions**|**Server**: built into `cheetah serve` — the model is exposed at `POST /mcp` for any MC

## 星数曲线

```mermaid
xychart-beta
    title "DA3M0/Cheetah 星数(近 7 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-06", "2026-12-09", "2026-12-13", "2026-12-27"]
    y-axis "stars" 59 --> 67
    line [60, 61, 62, 63, 64, 66, 66]
```

2026-11-28 60 → 2026-12-27 66（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `4ba5c65cc301` · [字段定义](../../DATASET.md)*
