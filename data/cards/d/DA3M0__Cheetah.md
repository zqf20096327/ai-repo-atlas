# DA3M0/Cheetah

⭐ 66 · Rust · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/DA3M0/Cheetah) · 个人维护

**Rust 编写的本地 LLM 推理引擎与 OpenAI 兼容 API 网关**

本地语言模型推理引擎，以 CLI 和 OpenAI 兼容 API 网关形态运行 Safetensors 解码器模型。核心机制包括 Ant 分层内存（按张量管理 VRAM/RAM/Disk 页级驻留）、原生 CPU 后端（mmap BF16 权重、AVX2 SIMD、int8 KV 缓存）与 Vulkan GPU 后端双路径。通过 `cheetah init` 将 Hugging Face 模型转换为自描述准备目录格式，不支持 GGUF。面向需要在本地运行模型并接入 Agent 的开发者；构建需 Rust 工具链与 C 编译器，Windows 原生 Vulkan 路径尚未经设备验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Ant 分层内存：张量级 VRAM/RAM/Disk 页级驻留控制
- OpenAI 兼容 API（/v1/chat/completions，SSE 流式、工具调用、API keys）
- MCP 双向支持：serve 内置 MCP Server，CLI 可作 MCP Client 进入 agentic loop
- 原生 CPU 与 Vulkan 双后端，声明式模型注册表覆盖多家族

## 适用场景

- 在本地通过 CLI 或兼容 API 运行 Qwen/Llama 等小型模型
- 为本地 Agent 提供带 MCP Server 的推理后端
- 受显存/内存限制的边缘设备上通过分层内存运行模型
- 接入 MCP 工具服务器的本地 agentic 推理实验

## 场景标签

`推理引擎` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Cheetah** is a local language-model CLI and OpenAI-compatible API gateway, written in Rust and C. It runs Safetens
> L11: |🔌 **OpenAI-compatible API**|`/v1/chat/completions` with SSE streaming, tool calls, API keys|
> L12: |🧰 **MCP, both directions**|**Server**: built into `cheetah serve` — the model is exposed at `POST /mcp` for any MC

## 星数曲线

```mermaid
xychart-beta
    title "DA3M0/Cheetah 星数(近 14 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-06", "2026-12-09", "2026-12-13", "2026-12-18"]
    y-axis "stars" 5 --> 71
    line [10, 19, 20, 21, 22, 53, 61, 60, 61, 62, 63, 64, 66, 66]
```

2026-11-19 10 → 2026-12-18 66（+56）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `455972a187a5` · [字段定义](../../DATASET.md)*
