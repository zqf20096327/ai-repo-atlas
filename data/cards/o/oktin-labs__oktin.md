# oktin-labs/oktin

⭐ 109 · Rust · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/oktin-labs/oktin) · [官网](https://oktin-labs.github.io/) · 组织维护

**本地无头 LLM 推理引擎：直接读取 SafeTensors 生成文本**

以 Rust 编写的单节点嵌入式 LLM 推理引擎，支持直接 mmap 加载 Hugging Face decoder-only SafeTensors 模型（Llama/Qwen2/2.5/Mistral/Gemma 类），无需 GGUF 转换。提供四种使用形态：CLI、Rust SDK（oktin-engine）、C-ABI 库（oktin-ffi）、本地 HTTP 网关（oktin-edge，暴露 OpenAI/Anthropic 兼容端点）。默认 2-8-bit 量化与压缩 KV cache，ZDR 模式限制磁盘留存；GPU 后端含 CUDA/Vulkan/ROCm/Metal，其中仅 CPU 与 NVIDIA CUDA 标注为硬件验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 直接读取 HF SafeTensors，免 GGUF 转换
- 四种形态：CLI / Rust SDK / C-ABI 库 / 本地 OpenAI、Anthropic 兼容 HTTP 网关
- ZDR 严格模式：0600 本地 socket、默认不写 .kv 与日志文件
- CPU（AVX-512/AVX2）与 NVIDIA CUDA 后端标注为硬件验证，Vulkan/ROCm/Metal 待硬件回执

## 适用场景

- 在自己的笔记本或服务器上本地运行 SafeTensors 格式文本模型
- 为已有 OpenAI/Anthropic 兼容工具提供本地推理后端
- 将 LLM 推理嵌入 Rust/C/Python 等自研应用

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L34: - **Is:** A single-node, embeddable headless LLM inference engine for standard decoder-only `SafeTensors` text-gene
> L126: |**Tier 2 — Backends**|`oktin-core` (CPU), `oktin-cuda`, `oktin-rocm`, `oktin-metal`, `oktin-vulkan`|The actual ma
> L13: - a **local API server** (`oktin-edge`) that works with OpenAI/Anthropic-compatible tools (like OpenCode or Claude 

## 星数曲线

```mermaid
xychart-beta
    title "oktin-labs/oktin 星数(近 6 点)"
    x-axis ["2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 0 --> 119
    line [3, 4, 18, 63, 89, 109]
```

2026-12-23 3 → 2026-12-30 109（+106）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `e862f75cbd5b` · [字段定义](../../DATASET.md)*
