# ShinMegamiBoson/lookatmyquant

⭐ 837 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/ShinMegamiBoson/lookatmyquant) · [官网](https://lookatmyquant.com) · 个人维护

**面向 Apple Silicon/CUDA/iOS 的 LLM 量化编译器与本地推理运行时**

LookAtMyQuant 提供一个量化编译器与多平台运行时：按 KL 散度度量逐块压缩对输出的损害，在给定体积预算下分配编码，产出可打包模型，运行于 Apple Silicon 的 MLX/Metal、NVIDIA CUDA 与 iOS/macOS 的 Swift。仓库发布多组量化模型：Inkling-2-Mini 的 6 种内存构建与闪存拆分方案、Sovereign 宪法微调检查点、Qwen3.5-4B Turbo4 与 Qwen3.8-27B 量化包，以及 Sentinel 本地欺骗监控器。MIT 许可，论文与结果在 lookatmyquant.com，检查点发布于 Hugging Face。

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

- 按 KL 散度最小化的 trellis 量化编译器，生成 lamq 命令行工具
- 26.4B MoE 模型打包至 3.9 GB 手机内存，含闪存拆分（RAM 3.9 GB + 闪存 5.6 GB）
- Turbo4 无损投机解码：Apple M5 Max 368.9 tok/s、H100 1,175.7 tok/s（median）
- Sentinel 0.39–4.5 GB 本地欺骗/后门监控器（0.8B–9B）

## 适用场景

- 在 iPhone/Mac 上以低内存本地运行大 MoE 模型
- 在 NVIDIA GPU 上做高吞吐 4-bit 推理
- 本地监控其他 LLM 的欺骗与后门行为

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: LookAtMyQuant is a quantization compiler and multi-platform runtime for Apple Silicon (MLX), NVIDIA GPUs (CUDA), and
> L80: ### Apple Silicon (MLX)
> L85: pip install git+https://github.com/ShinMegamiBoson/lookatmyquant.git

## 星数曲线

```mermaid
xychart-beta
    title "ShinMegamiBoson/lookatmyquant 星数(近 4 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 775 --> 842
    line [780, 803, 813, 837]
```

2026-12-06 780 → 2026-12-10 837（+57）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `2f9ad689158b` · [字段定义](../../DATASET.md)*
