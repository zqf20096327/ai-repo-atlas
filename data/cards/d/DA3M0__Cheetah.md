# DA3M0/Cheetah

⭐ 66 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/DA3M0/Cheetah) · 个人维护

**本地 LLM 推理引擎与 OpenAI 兼容 API 网关，面向 agent 与边缘场景**

用 Rust 和 C 编写的本地语言模型 CLI 与 OpenAI 兼容 API 网关：运行 Safetensors 解码器模型（不支持 GGUF），提供 CPU（AVX2/BF16 mmap）与 Vulkan 双后端，带 Ant 分层内存机制按张量在 VRAM/RAM/磁盘间调度。提供 /v1/chat/completions（SSE 流式、工具调用、API key、JSON 结构化输出）、内置 MCP server 与 MCP client 双向能力，支持 LLaVA-OneVision 类视觉模型（image feature）。安装为源码优先路径：一键安装脚本或 cargo build，Windows 暂无安装器，macOS 安装路径尚待端到端验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容 /v1/chat/completions 端点：SSE 流式、工具调用、API key、JSON 语法约束输出
- Ant 分层内存：按张量页级 VRAM/RAM/Disk 驻留控制
- 内置 MCP server（POST /mcp）与 MCP client（agentic 工具循环）双向支持
- CPU/Vulkan 双后端，支持 Q8/Q4 运行时量化与 int8 KV cache

## 适用场景

- 在本地为 agent 提供 OpenAI 兼容的模型推理端点
- 边缘设备上用分层内存控制模型内存占用
- 通过 MCP 让模型调用外部工具完成 agentic 任务
- 消费 Hugging Face 上的 Qwen2 等开源模型做本地推理

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: **Cheetah** is a local language-model CLI and OpenAI-compatible API gateway, written in Rust and C. It runs Safetens
> L11: |🔌 **OpenAI-compatible API**|`/v1/chat/completions` with SSE streaming, tool calls, API keys|
> L12: |🧰 **MCP, both directions**|**Server**: built into `cheetah serve` — the model is exposed at `POST /mcp` for any MC

## 星数曲线

```mermaid
xychart-beta
    title "DA3M0/Cheetah 星数(近 8 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-06", "2026-12-09", "2026-12-13", "2026-12-25"]
    y-axis "stars" 59 --> 67
    line [61, 60, 61, 62, 63, 64, 66, 66]
```

2026-11-26 61 → 2026-12-25 66（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `7f28cbafe511` · [字段定义](../../DATASET.md)*
