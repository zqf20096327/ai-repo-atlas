# thefullctx/bare-engine

⭐ 24 · Rust · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/thefullctx/bare-engine) · [官网](https://bareengine.dev) · 组织维护

**面向 NVIDIA DGX Spark (GB10) 的单二进制 LLM 推理引擎**

以单个 Rust 二进制发布的 LLM 推理引擎，专门针对 NVIDIA DGX Spark 的 GB10 芯片（Blackwell sm_121a）编写 CUDA 内核，不含 Python/PyTorch/Docker。提供 OpenAI 与 Anthropic 兼容的 HTTP API（含 tool_calls 与 vision），支持从 Hugging Face 流式加载 safetensors 权重、NVFP4/MXFP8/FP8/BF16 精度、热插拔 LoRA 适配器、无损投机解码与 262K 上下文分页 KV。仅支持清单内列出的模型架构，拒绝 llama、gemma3 等未注册架构；v0.10.1 起改为非商业用途 source-available 许可。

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

- 单个约 25 MB 的 Rust 二进制，无 Python/PyTorch/Docker 依赖
- 原生 sm_121a CUDA 内核：NVFP4/MXFP8 Tensor-Core 计算，无 cuBLAS 与通用回退
- OpenAI 与 Anthropic Messages API 服务端，Claude Code 可作为其后端本地运行
- 热插拔多 LoRA、无损投机解码（DFlash2/DSpark）与 NVMe prefix cache

## 适用场景

- 在 DGX Spark 上本地托管模型并通过 OpenAI/Anthropic API 调用
- 让 Claude Code 以本地模型为后端进行编码工作
- 在 4-bit 冻结检查点上热切换多个 LoRA 适配器做实验

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5:  Fast, lightweight LLM inference built only for NVIDIA DGX Spark (GB10).
> L116: - **Agentic HTTP/SSE Server:** OpenAI (`/v1/chat/completions`, stateless `/v1/responses`, `/v1/completions`, `n = 

## 星数曲线

```mermaid
xychart-beta
    title "thefullctx/bare-engine 星数(近 7 点)"
    x-axis ["2026-12-16", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 15 --> 25
    line [16, 17, 20, 21, 22, 24, 24]
```

2026-12-16 16 → 2027-01-02 24（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `79c06571ad0f` · [字段定义](../../DATASET.md)*
