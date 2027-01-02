# shisa-ai/hipEngine

⭐ 110 · Python · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/shisa-ai/hipEngine) · 组织维护

**面向 AMD Radeon GPU 的 ROCm 原生本地 LLM 推理引擎**

hipEngine 是 ROCm 原生的本地推理引擎，主要由 Python 宿主程序与自研 HIP 内核组成，不依赖 PyTorch 运行时，支持模型加载、文本生成与 OpenAI 兼容的 API 服务。主要面向 AMD RDNA 3（gfx1100）与 Strix Halo（gfx1151）GPU，也提供 NVIDIA Blackwell 上单一模型的后端。支持 GGUF 等多种权重格式、连续批处理、前缀缓存、共享 KV 池、MTP 投机解码；限制包括每 GPU 仅容纳一个模型、模型不能跨 GPU 拆分。通过 PyPI wheel 或源码安装，要求 Linux x86-64 与 ROCm。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自研 HIP 内核，无 PyTorch 运行时依赖
- OpenAI 兼容服务器：completion、chat、SSE、tools、结构化输出校验
- 连续批处理、前缀缓存（Radix 默认开启）与共享 KV 池
- 支持 GGUF、safetensors、MLX 等多种权重格式的语言与多模态模型

## 适用场景

- 在 Strix Halo 或 RX 7900 XTX / W7900 上本地运行 LLM
- 为接受 OpenAI base URL 的客户端提供本地推理 API
- 多请求并发的 Agent 场景推理服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: hipEngine is a ROCm-native local inference engine built primarily for AMD
> L19: - **Drop-in support for existing clients.** The included OpenAI-compatible server
> L242: |AMD|Linux x86-64, Python 3.11+ and ROCm with `hipcc` and `libamdhip64.so`|

## 星数曲线

```mermaid
xychart-beta
    title "shisa-ai/hipEngine 星数(近 4 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 104 --> 111
    line [105, 106, 110, 110]
```

2026-12-27 105 → 2027-01-02 110（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `b3fa5d9234eb` · [字段定义](../../DATASET.md)*
