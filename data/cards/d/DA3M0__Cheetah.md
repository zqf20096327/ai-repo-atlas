# DA3M0/Cheetah

⭐ 66 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/DA3M0/Cheetah) · 个人维护 · 中文 README

**给开发者的本地 LLM 推理引擎：Rust 编写，CPU/Vulkan 双后端**

用 Rust 和 C 编写的本地语言模型 CLI 与 OpenAI 兼容 API 网关，运行 Safetensors 解码器模型。核心机制包括 Ant 分层内存（按张量在 VRAM/RAM/Disk 间调度真实内存页）、原生 CPU 后端（mmap BF16 权重、AVX2 SIMD、int8 KV 缓存）与 Vulkan GPU 后端；提供 cheetah init 将 Hugging Face 模型转换为 prepared 目录格式，不支持 GGUF。通过 cheetah serve 暴露 /v1/chat/completions（SSE 流式、工具调用、API key），并内置 MCP server/client 双向能力。安装器支持 Linux/macOS；macOS GPU（MoltenVK）与 Windows 安装包为后续计划。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容 API 网关（/v1/chat/completions，SSE 流式、工具调用、API key）
- Ant 分层内存：per-tensor VRAM/RAM/Disk 页级驻留控制
- CPU 与 Vulkan 双后端，支持运行时 Q8/Q4 量化与 int8 KV 缓存
- MCP 双向：serve 内置 MCP server，CLI 可作为 MCP client 接入外部工具

## 适用场景

- 在本地机器运行 Qwen 等开源模型进行对话
- 为 Agent 提供 OpenAI 兼容的本地推理端点
- 通过 MCP 协议把模型接入工具调用工作流
- 在受限内存的边缘设备上用分层内存运行模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **Cheetah** is a local language-model CLI and OpenAI-compatible API gateway, written in Rust and C. It runs Safetens
> L11: |🔌 **OpenAI-compatible API**|`/v1/chat/completions` with SSE streaming, tool calls, API keys|

## 星数曲线

```mermaid
xychart-beta
    title "DA3M0/Cheetah 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-06", "2026-12-09", "2026-12-13", "2026-12-24"]
    y-axis "stars" 52 --> 67
    line [53, 61, 60, 61, 62, 63, 64, 66, 66]
```

2026-11-25 53 → 2026-12-24 66（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `eaf1d701e438` · [字段定义](../../DATASET.md)*
