# asher/mlx-kquant

⭐ 13 · C++ · MIT · 推送 2026-12-26 · [GitHub](https://github.com/asher/mlx-kquant) · 个人维护

**给 Apple Silicon MLX 用户的 K-quant 量化与微调工具链**

以 C++/Metal 扩展形式为官方 mlx wheel 增加 K-quant 超块与逐块整数编解码的原生算子（kq.* 命名空间），覆盖 23 种编解码格式，并配套 quantize/run/chat/lora/fuse 等 Python CLI，可将模型量化为 K-quant MLX safetensors 检查点，支持加载推理、LoRA 微调与融合。要求 macOS 26.2+ 与 Apple Silicon，Linux 仅支持 CPU 路径；mlx 版本以 == 精确锁定，升级可能需重新编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 23 种编解码格式：10 种 K-quant/legacy、9 种 IQ、mxfp4/nvfp4/mxfp8 等
- C++/Metal 原生算子，构建期编译 metallib，无运行时 JIT
- quantize/run/chat/lora/fuse 一体化 CLI 工具链
- 量化检查点可经 shim 透明接入 stock mlx-lm

## 适用场景

- 在 Apple Silicon 上量化模型并本地运行推理
- 对量化后的模型做 LoRA 微调并融合回检查点
- 直接调用 kq.* 算子在 MLX 项目中构建量化推理

## 场景标签

`微调` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5: Bring **K-quant precision to MLX** on Apple Silicon: a C++/Metal
> L30: - **Tooling** (Python) - `mlx-kquant quantize / run / chat / lora / fuse` (plus `verify`, `inspect`,
> L53: **macOS 26.2 (Tahoe) or later on Apple Silicon.** Prebuilt wheels (CPython 3.11-3.14):

## 星数曲线

```mermaid
xychart-beta
    title "asher/mlx-kquant 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-07", "2026-12-14", "2026-12-29"]
    y-axis "stars" 10 --> 14
    line [11, 12, 13, 13]
```

2026-11-30 11 → 2026-12-29 13（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `21acbc18dfb0` · [字段定义](../../DATASET.md)*
