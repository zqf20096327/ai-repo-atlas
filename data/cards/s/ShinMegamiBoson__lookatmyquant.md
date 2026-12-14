# ShinMegamiBoson/lookatmyquant

⭐ 1,099 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/ShinMegamiBoson/lookatmyquant) · [官网](https://lookatmyquant.com) · 个人维护

**量化编译器与 Apple Silicon/CUDA/iOS 运行时，为本地量化 LLM 服务**

LookAtMyQuant 提供一个量化编译器和覆盖 Apple Silicon (MLX)、NVIDIA GPU (CUDA) 与 iOS/macOS (Swift) 的多平台运行时。编译器以与全精度模型的 KL 散度衡量压缩损伤，按体积预算为模型各部分选择编码。发布内容包括 Qwen4-35B-A3B 与 Inkling-2-Mini 的多档量化版本、磁盘流式 mobile splits、原生 MTP 投机解码头、4 档视觉编码器、Sentinel 本地监控器等；模型权重发布在 Hugging Face，代码为 MIT 许可。性能数据在 AIME/GPQA/LiveCodeBench 等基准上给出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 量化编译器按 KL 散度最小化选择编码，支持从 3.5 GB 到 18.6 GB 多档位
- 磁盘流式 mobile split：内存常驻热专家，冷专家与 n-gram 事实表从 SSD 按需读取
- 原生 MTP 投机解码头（3-bit rtr3，373.6 MB）与 4 档压缩视觉编码器
- 发布版运行在 Apple M5 Max (MLX) 与 NVIDIA H100 (CUDA)，并支持 Swift/iOS

## 适用场景

- 在 iPhone/苹果设备内存预算内运行 26.4B MoE 大模型
- 为 H100 等 NVIDIA GPU 部署量化模型并获得投机解码加速
- 对量化模型的数学、代码、多语言与视觉任务做基准评估

## 场景标签

`模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: LookAtMyQuant is a quantization compiler and multi-platform runtime for Apple Silicon (MLX), NVIDIA GPUs (CUDA), and
> L5: The papers, methods, and full results live at lookatmyquant.com: LookAtMyQuant compiler, LookAtMyQuant 2, Encycloped

## 星数曲线

```mermaid
xychart-beta
    title "ShinMegamiBoson/lookatmyquant 星数(近 7 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 749 --> 1130
    line [780, 803, 813, 837, 970, 1060, 1099]
```

2026-12-06 780 → 2026-12-14 1,099（+319）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `ea3c9cb7b935` · [字段定义](../../DATASET.md)*
