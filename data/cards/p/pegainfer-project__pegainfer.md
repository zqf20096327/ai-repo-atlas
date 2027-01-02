# pegainfer-project/pegainfer

⭐ 779 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/pegainfer-project/pegainfer) · [官网](https://pegainfer.org/) · 组织维护

**面向 GPU 部署者的 Rust+CUDA LLM 推理服务引擎**

以纯 Rust 实现的 LLM 推理服务引擎，通过 OpenAI 兼容 API 提供 /v1/completions 与 /v1/chat/completions 流式接口，无需 PyTorch 或 Python 运行时。架构上每个模型线拥有独立的调度器与内核，共享 KV 缓存与 GPU 基础设施；默认启用 Qwen3，其余模型线（DeepSeek-V2-Lite、Kimi-K2、GLM-5.2 等）通过 cargo feature 构建。预编译二进制需 Linux x86_64、compute capability 8.x–12.x 的 NVIDIA GPU、驱动 580+，也可从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容 API（/v1/completions 与 /v1/chat/completions，支持流式）
- 纯 Rust + CUDA，无 PyTorch/Python 运行时
- 模型自有引擎架构：各模型独立调度器与内核，共享 KV 与 GPU 基础设施
- 支持张量并行、专家并行、前缀缓存、KV offload、P/D 分离等部署形态

## 适用场景

- 在 NVIDIA GPU 服务器上以 OpenAI 兼容接口部署 Qwen3 等开源模型
- 从源码构建特定模型线（如 Kimi-K2 多卡 EP）的推理服务
- 对比评估不同推理引擎的内存占用与启动时间

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L1: PegaInfer — LLM inference in Rust and CUDA. Built in Rust. Tuned for production inference.
> L20: PegaInfer serves LLMs through an OpenAI-compatible API. Each model owns its scheduler, state, and kernels; serving 
> L118: Only **`qwen3`** is enabled by default, including in the prebuilt binary. Build other lines with `--features <feat

## 星数曲线

```mermaid
xychart-beta
    title "pegainfer-project/pegainfer 星数(近 19 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 753 --> 781
    line [755, 757, 758, 760, 761, 763, 764, 765, 766, 767, 768, 770, 772, 771, 772, 773, 778, 779, 779]
```

2026-12-04 755 → 2027-01-02 779（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `76f193e3ba8f` · [字段定义](../../DATASET.md)*
