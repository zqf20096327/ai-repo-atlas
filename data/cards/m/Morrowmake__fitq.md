# Morrowmake/fitq

⭐ 187 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/Morrowmake/fitq) · 组织维护

**开源权重压缩格式与量化转换工具，面向 LLM 推理部署者**

FITQ 定义了一个开放、引擎无关的模型权重压缩格式（.fitq），配套格式规范（CC BY 4.0）、C99 参考解码器、Python 读取器、一致性测试向量，以及 Apache-2.0 的 fitq Python 包，提供多架构 CUDA/Metal/ROCm trellis 编码器，将 HuggingFace 稠密与 MoE 模型量化为 .fitq 文件。包含量化规划、自校准、KL 评测与验证子命令。当前多数推理后端尚未实现或未经硬件调优，推理内核首发于 TensorFold。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 开放的 .fitq 权重格式规范 v1（CC BY 4.0）与 C99 参考解码器、19/19 测试向量通过
- fitq Python 包提供 plan/quantize/self-calib/eval/verify 等子命令，支持 HuggingFace 稠密与 MoE 模型
- CUDA（sm_80+）、Apple Metal、AMD ROCm Wave32 三种转换器后端
- 2.0–6.0 bpw 七种 trellis 码型混合精度，逐层与逐专家位宽分配

## 适用场景

- 把 HuggingFace 稠密或 MoE 模型量化为低比特权重以减小体积
- 对量化后的模型做 KL 散度评测与基线对比
- 为自己的推理引擎实现 .fitq 解码器并验证一致性

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L12: **FITQ** is an open, engine-agnostic, hardware-portable weight format for large dense and Mixture-of-Experts (MoE) 
> L14: This repository contains the complete **FITQ** format specification, normative C99 reference decoder and test-vecto
> L68: |**FITQ Converter (`fitq plan \|quantize \|self-calib \|eval \|eval-compare \|drafter \|verify`)**|**Released & tes

## 星数曲线

```mermaid
xychart-beta
    title "Morrowmake/fitq 星数(近 21 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 4 --> 203
    line [20, 35, 38, 41, 45, 48, 55, 60, 64, 71, 78, 83, 91, 98, 100, 102, 104, 110, 119, 125, 187]
```

2026-12-04 20 → 2026-12-26 187（+167）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `a544c9e090d1` · [字段定义](../../DATASET.md)*
