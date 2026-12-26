# thefullctx/bare-engine

⭐ 21 · Rust · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/thefullctx/bare-engine) · [官网](https://bareengine.dev) · 组织维护

**面向 NVIDIA DGX Spark/GB10 的本地 LLM 推理引擎**

BARE 是一个仅针对 NVIDIA DGX Spark（GB10 Blackwell sm_121a）的 LLM 推理引擎，提供单个 Rust 二进制（约 25 MB），不依赖 Python/PyTorch/Docker。原生 NVFP4/MXFP8 Tensor Core kernel，支持无损投机解码（DFlash2/DSpark）、多 LoRA 热切换、262K 上下文与 NVMe 前缀缓存，内置 OpenAI 与 Anthropic 兼容 API 的 HTTP/SSE 服务器，可让 Claude Code 以本地模型为后端运行。权重从 Hugging Face safetensors 直接流式加载。注意：v0.10.1 起改为非商业用途 source-available 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制安装（约 25 MB），无 Python/PyTorch/Docker 依赖
- OpenAI 与 Anthropic Messages API 兼容服务器，可作 Claude Code 本地后端
- 无损投机解码（DFlash2/DSpark）与多 LoRA 热切换
- 支持 NVFP4/MXFP8/FP8/BF16 权重格式与 262K 上下文

## 适用场景

- 在 DGX Spark 上本地跑推理服务，通过 OpenAI/Anthropic API 调用
- 让 Claude Code 接本地模型后端，工具调用全离线运行
- 在冻结 4-bit 检查点上热切换 LoRA 适配器
- 需要长上下文（262K）本地推理的场景

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5:  Fast, lightweight LLM inference built only for NVIDIA DGX Spark (GB10).
> L116: - **Agentic HTTP/SSE Server:** OpenAI (`/v1/chat/completions`, `/v1/completions`, `n = 1..=8`, `response_format` J

## 星数曲线

```mermaid
xychart-beta
    title "thefullctx/bare-engine 星数(近 5 点)"
    x-axis ["2026-12-16", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 15 --> 22
    line [16, 17, 20, 21, 21]
```

2026-12-16 16 → 2026-12-26 21（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `1b57df2cef5f` · [字段定义](../../DATASET.md)*
