# DA3M0/Cheetah

⭐ 66 · Rust · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/DA3M0/Cheetah) · 个人维护

**本地 LLM 推理引擎：CPU/Vulkan 双后端，兼容 OpenAI API**

用 Rust 和 C 编写的本地语言模型 CLI 与 OpenAI 兼容 API 网关，运行 Safetensors 格式 decoder 模型。核心机制包括 Ant 分层内存（张量级的 VRAM/RAM/Disk 逐页驻留控制）、原生 CPU 后端（mmap BF16 权重、AVX2 SIMD、int8 KV 缓存、KV 前缀缓存）和 Vulkan GPU 后端（整层合并提交）。提供 /v1/chat/completions（SSE 流式、工具调用）、内置 MCP 服务器与客户端、JSON 结构化输出、图像输入（LLaVA-OneVision）。安装需从源码编译，支持 hf-mirror 镜像下载模型。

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

- Ant 分层内存：per-tensor VRAM/RAM/Disk 驻留，0.5B 模型闲置 RSS 可低至约 123 MB
- 双后端：原生 CPU（AVX2、int8 KV 缓存）与 Vulkan GPU（整层合并提交、设备驻留 KV）
- OpenAI 兼容 /v1/chat/completions（SSE 流式、工具调用、JSON 模式），内置 MCP 服务器与客户端
- 运行时量化（Q8/Q4）与 hf-mirror 镜像下载、断点续传 + sha256 校验

## 适用场景

- 在本地终端通过 CLI 或 OpenAI 兼容接口运行小型 LLM
- 为本地 Agent 提供带 MCP 工具调用的推理后端
- 在 VRAM/RAM 受限的边缘设备上用分层内存加载模型
- 通过 Vulkan 后端在无 CUDA 环境的 GPU 上推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **Cheetah** is a local language-model CLI and OpenAI-compatible API gateway, written in Rust and C. It runs Safetens
> L11: |🔌 **OpenAI-compatible API**|`/v1/chat/completions` with SSE streaming, tool calls, API keys|
> L12: |🧰 **MCP, both directions**|**Server**: built into `cheetah serve` — the model is exposed at `POST /mcp` for any MC

## 星数曲线

```mermaid
xychart-beta
    title "DA3M0/Cheetah 星数(近 12 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-06", "2026-12-09", "2026-12-13", "2026-12-20"]
    y-axis "stars" 16 --> 70
    line [20, 21, 22, 53, 61, 60, 61, 62, 63, 64, 66, 66]
```

2026-11-21 20 → 2026-12-20 66（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `1d8f3c7a5e92` · [字段定义](../../DATASET.md)*
