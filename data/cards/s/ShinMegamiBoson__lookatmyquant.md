# ShinMegamiBoson/lookatmyquant

⭐ 1,060 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/ShinMegamiBoson/lookatmyquant) · [官网](https://lookatmyquant.com) · 个人维护

**面向 Apple Silicon/CUDA/iOS 的 LLM 量化编译器与多平台运行时**

提供量化编译器与多平台推理运行时：按存储片段以 KL 散度衡量压缩损伤，为每段选择编码使模型在大小预算内损失最小。发布 Qwen4-35B-A3B、Inkling-2-Mini 等量化版本，含移动端磁盘流式 split、原生 MTP 投机解码、4 级视觉编码压缩与本地 deception monitor。运行时覆盖 Apple Silicon（MLX）、NVIDIA CUDA 与 Swift/iOS，checkpoint 发布于 Hugging Face，MIT 许可，论文与方法在其网站。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- KL 散度驱动的按片段量化编译，支持大小预算下的编码选择
- Qwen4-35B-A3B 多档量化版本：3.5 GB 移动端磁盘流式 split 至 18.6 GB 全精度对齐
- 原生 3-bit MTP 投机解码与 4 级压缩视觉编码器（2.5bpw/bf16）
- 运行时覆盖 MLX、CUDA 与 Swift/iOS，含 0.39–4.5 GB 本地 Sentinel 监控

## 适用场景

- 在手机内存预算内运行 26.4B MoE 模型
- 在 Apple Silicon 或 NVIDIA GPU 上运行量化 LLM 推理
- 对发布模型进行本地监控推理

## 场景标签

`模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: LookAtMyQuant is a quantization compiler and multi-platform runtime for Apple Silicon (MLX), NVIDIA GPUs (CUDA), and
> L5: The papers, methods, and full results live at lookatmyquant.com: LookAtMyQuant compiler, LookAtMyQuant 2, Encycloped

## 星数曲线

```mermaid
xychart-beta
    title "ShinMegamiBoson/lookatmyquant 星数(近 6 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 752 --> 1088
    line [780, 803, 813, 837, 970, 1060]
```

2026-12-06 780 → 2026-12-13 1,060（+280）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `ed626e96d136` · [字段定义](../../DATASET.md)*
