# DA3M0/Cheetah

⭐ 66 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/DA3M0/Cheetah) · 个人维护

**Rust 本地 LLM 推理引擎：提供 CLI 与 OpenAI 兼容 API**

用 Rust 和 C 编写的本地语言模型推理引擎，运行 Safetensors 解码器模型。核心机制包括 Ant 分层内存（页级 VRAM/RAM/Disk 驻留控制）、原生 CPU 与 Vulkan 双后端（Metal 见主题标签）、运行时 Q8/Q4 量化、int8 KV 缓存、投机解码与 MCP 双向支持（serve 内置 MCP server，CLI 可作为 MCP client 调用外部工具）。提供 OpenAI 兼容 /v1/chat/completions 端点（SSE 流式、工具调用、API key、JSON 结构化输出）。面向构建 agent 与边缘计算场景的开发者。Windows 无安装器，需源码构建。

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

- Ant 分层内存：按张量做页级 VRAM/RAM/Disk 驻留控制
- OpenAI 兼容 API（SSE 流式、工具调用、JSON mode）
- MCP 双向：内置 server，CLI 亦可作 client 接入 MCP 工具
- 原生 CPU（AVX2）与 Vulkan 两个后端，运行时 Q8/Q4 量化

## 适用场景

- 在本地机器上运行开源模型做推理
- 为 agent 应用提供 OpenAI 兼容的本地推理端点
- 显存受限设备上通过分层内存与量化运行模型
- 通过 MCP 协议让模型调用本地工具

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: **Cheetah** is a local language-model CLI and OpenAI-compatible API gateway, written in Rust and C. It runs Safetens
> L11: |🔌 **OpenAI-compatible API**|`/v1/chat/completions` with SSE streaming, tool calls, API keys|
> L12: |🧰 **MCP, both directions**|**Server**: built into `cheetah serve` — the model is exposed at `POST /mcp` for any MC

## 星数曲线

```mermaid
xychart-beta
    title "DA3M0/Cheetah 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-09", "2026-12-13", "2027-01-02"]
    y-axis "stars" 61 --> 67
    line [62, 63, 64, 66, 66]
```

2026-12-04 62 → 2027-01-02 66（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `d02719a2c9f6` · [字段定义](../../DATASET.md)*
