# PaddlePaddle/HALOps

⭐ 28 · Cuda · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/PaddlePaddle/HALOps) · 组织维护 · 中文 README

**面向开发者的 NVIDIA SM100 GPU LLM 推理算子库**

ERNIE 团队基于 CUTLASS/CuTe 开发的 LLM 推理算子库，针对 SM100 架构使用 tcgen05、TMEM、TMA，覆盖 Attention、MoE、MLA 热点路径，通过 PDL、多流重叠、算子融合与 MegaKernel 减少核间空泡。提供 GQA 变长 prefill 与分页 KV decode、FP8/FP4 块缩放 GEMM、MegaKernel 稀疏 MLA 与低延迟 decode 算子。仅支持 SM100 GPU 与 CUDA 13.0+，提供预编译 wheel 与源码构建两种安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 CUTLASS/CuTe 直接使用 tcgen05、TMEM 与 TMA，覆盖 Attention/MoE/MLA 热点路径
- FP8 (MXFP8) 与 FP4 (NVFP4/MXFP4) 块缩放 GEMM 支持稠密、批量与 MoE 分组负载
- MegaKernel 稀疏 MLA 与 MegaLLMoE，去除核间调度与中间显存往返
- 提供 NF12 权重打包，打包后可释放原 BF16 权重，FP32 累加输出 BF16

## 适用场景

- 在 SM100 GPU 上部署 LLM 推理并替换底层 GEMM/Attention 算子
- 长上下文、小批量 decode 场景调用低延迟算子
- 为自研推理引擎集成量化算子与分组量化流程

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L13: HALOps (High-performance Accelerated LLM Operators) is a high-performance operator library for large language model
> L19: HALOps is designed from the ground up for the SM100 architecture. Built on CUTLASS / CuTe, it uses tcgen05, TMEM an
> L35: ## Hardware and Software Requirements

## 星数曲线

```mermaid
xychart-beta
    title "PaddlePaddle/HALOps 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 27 --> 29
    line [28, 28]
```

2026-12-03 28 → 2027-01-02 28（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `ced6ab50f839` · [字段定义](../../DATASET.md)*
