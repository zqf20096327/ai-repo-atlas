# ShinMegamiBoson/lookatmyquant

⭐ 970 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/ShinMegamiBoson/lookatmyquant) · [官网](https://lookatmyquant.com) · 个人维护

**面向 Apple Silicon/CUDA/iOS 的 LLM 量化编译器与多平台运行时**

提供量化编译器与多平台运行时：按 KL 散度度量逐块压缩对输出的影响，在给定体积预算内选择编码，使模型装入目标内存；支持 Apple Silicon（MLX）、NVIDIA GPU（CUDA）与 iOS/macOS（Swift），并包含磁盘流式 MoE 分片、4-bit 投机解码与本地监视器。已发布多个量化模型检查点于 Hugging Face，代码采用 MIT 许可。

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

- 基于 KL 散度逐块选择的量化编译器，支持体积预算约束
- 提供 MLX/CUDA/Swift 三类运行时
- 支持磁盘流式 MoE 分片（Compact/FullTable 双版本）
- Turbo4 4-bit 投机解码保持与稠密 4-bit 解码 bit-exact

## 适用场景

- 把大参数量 MoE 模型压缩到手机内存可运行的体积
- 在 Apple Silicon 与 NVIDIA GPU 上本地运行量化模型
- 发布按内存分级的多档量化模型检查点

## 场景标签

`模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: LookAtMyQuant is a quantization compiler and multi-platform runtime for Apple Silicon (MLX), NVIDIA GPUs (CUDA), and
> L5: The papers, methods, and full results live at lookatmyquant.com: LookAtMyQuant compiler, LookAtMyQuant 2, Encycloped

## 星数曲线

```mermaid
xychart-beta
    title "ShinMegamiBoson/lookatmyquant 星数(近 5 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 761 --> 989
    line [780, 803, 813, 837, 970]
```

2026-12-06 780 → 2026-12-12 970（+190）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `efd2058010fd` · [字段定义](../../DATASET.md)*
