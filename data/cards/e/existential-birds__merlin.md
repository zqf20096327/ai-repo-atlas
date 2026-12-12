# existential-birds/merlin

⭐ 4 · Rust · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/existential-birds/merlin) · 个人维护

**面向 Apple Silicon 的原生 Rust+Metal 文本 LLM 推理引擎**

用 Rust 编写、直接调用 Metal 的纯文本 LLM 推理引擎，可直接加载 Hugging Face BF16 与 MLX 量化 safetensors（affine 4/6/8-bit、mixed-4-8、mxfp8、nvfp4），无需 Python 运行时或 GGUF 转换。支持 Qwen3.5（Gated DeltaNet+GQA 混合架构）与 Inkling-2-Mini（looped MoE）两个模型家族；内置 merlin serve 提供 OpenAI 兼容端点（chat/completions、logprobs、models、health）。限制：仅单流、纯文本、仅上述两个模型家族，暂无量化 KV cache 与 prefix caching。安装需 Rust 1.92+ 与 Xcode/Metal 工具链，从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 直接加载 HF BF16 与 MLX 量化 safetensors，无 Python 运行时、无 GGUF 转换
- merlin serve 提供 OpenAI 兼容 API（/v1/chat/completions、/v1/logprobs）
- 8 种权重格式（BF16/--bf12/量化）在 M4 Max 上给出基准与 KL/greedy parity 校验数据
- 每个 Metal kernel 以纯 CPU f64 参考做差分测试

## 适用场景

- 在 Apple Silicon Mac 上本地运行 Qwen3.5 或 Inkling-2-Mini 推理
- 通过 OpenAI 兼容端点接入本地模型服务
- 复现/校验 M 系列 GPU 上的推理性能与数值一致性基准

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L1: # Merlin
> L5: Native Rust + Metal text-only LLM inference engine for Apple Silicon. Loads Hugging Face BF16 and MLX quantized safe
> L63: - **Server (`merlin serve`):** OpenAI-compatible `POST /v1/chat/completions` (sync + SSE, `enable_thinking`), `POST

## 星数曲线

```mermaid
xychart-beta
    title "existential-birds/merlin 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-10 4 → 2026-12-12 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `5563dd17157d` · [字段定义](../../DATASET.md)*
