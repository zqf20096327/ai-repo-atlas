# mohdyaser/FlashUniQ

⭐ 4 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/mohdyaser/FlashUniQ) · 个人维护

**面向 Apple Silicon 的通用 GGUF 模型快速量化工具**

FlashUniQ 提供零校准的通用 2D 码本量化方法（VQ2D_K256 + H₁₆），可在 7–30 秒内转换任意 GGUF 模型，无需校准数据集或 imatrix，输出需配合打过补丁的 llama.cpp Metal 后端运行。机制包括 Hadamard 旋转、全模型共享的 1 KB 固定码本、敏感张量自动豁免，以及可选的实验性 2-Stage MIPS LM Head。仅支持 Apple Silicon Mac（M1–M5），通过源码克隆并构建补丁版 Metal 后端使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零校准转换 GGUF 模型（BF16/Q8/Q4_K_XL/NVFP4），转换耗时 7–30 秒
- 全模型共享的 1 KB 2D 固定码本，4.25 bpw
- 支持 MTP 投机验证与并发批量推理（BS=2..16 硬件 MMA）
- 可选实验性 2-Stage MIPS LM Head（默认关闭）

## 适用场景

- 在 Mac 上对 GGUF 模型做快速量化以减小体积
- 在 Apple Silicon 上提升 llama.cpp 单流与批量推理速度
- 无需准备校准数据集即可量化任意 GGUF 模型

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: **Zero-calibration universal 2D codebook quantization (`VQ2D_K256 + H₁₆`) for Apple Silicon Metal (`llama.cpp`).** *
> L67: * macOS on Apple Silicon (M1–M5), Xcode Command Line Tools (`clang`), `cmake`, Python 3.10+
> L76: # Patches a local copy of llama.cpp (leaves your original install untouched)

## 星数曲线

```mermaid
xychart-beta
    title "mohdyaser/FlashUniQ 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-25 4 → 2026-12-26 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `113bdf2bdf0a` · [字段定义](../../DATASET.md)*
