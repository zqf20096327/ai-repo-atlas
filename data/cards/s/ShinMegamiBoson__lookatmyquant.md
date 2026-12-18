# ShinMegamiBoson/lookatmyquant

⭐ 1,356 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/ShinMegamiBoson/lookatmyquant) · [官网](https://lookatmyquant.com) · 个人维护

**为 Apple Silicon 与 NVIDIA GPU 压缩并运行大模型的量化编译器与运行时**

提供量化编译器与多平台推理运行时：按 KL 散度衡量每段权重的压缩损失，在尺寸预算内选择编码，支持 MLX、CUDA 与 Swift/iOS 目标。发布 DeepSeek、Qwen、Inkling 等模型的多个量化档位表，含磁盘流式专家、 speculative decoding 与视觉编码器的多精度变体；服务器暴露 /v1/models 与 /v1/chat/completions 接口，通过 pip 从源码安装，代码采用 MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 KL 散度的逐段量化分配编译器，另有思考轨迹校准模式
- 支持 MLX（Apple Silicon）、CUDA（NVIDIA）与 Swift（iOS/macOS）运行时
- 兼容 OpenAI 风格 /v1/chat/completions 接口的服务器
- 内置 3-bit 投机解码 MTP 头与 4 档视觉编码器

## 适用场景

- 在显存或统一内存预算内选档运行大模型推理
- 在 Apple Silicon 或 NVIDIA GPU 上自托管模型服务
- 将 MoE 模型压缩到移动端可运行的体积

## 场景标签

`模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: LookAtMyQuant is a quantization compiler and multi-platform runtime for Apple Silicon (MLX), NVIDIA GPUs (CUDA), and
> L26: Install with `python -m pip install -e .` on Apple Silicon or `python -m pip install -e '.[cuda]'` on NVIDIA. The s
> L42: The server lists models at `/v1/models`. Both streaming and non-streaming responses from `/v1/chat/completions` put

## 星数曲线

```mermaid
xychart-beta
    title "ShinMegamiBoson/lookatmyquant 星数(近 11 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 723 --> 1413
    line [780, 803, 813, 837, 970, 1060, 1099, 1152, 1248, 1271, 1356]
```

2026-12-06 780 → 2026-12-18 1,356（+576）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `2925c79540a8` · [字段定义](../../DATASET.md)*
