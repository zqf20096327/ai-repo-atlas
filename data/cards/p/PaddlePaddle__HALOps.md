# PaddlePaddle/HALOps

⭐ 28 · Cuda · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/PaddlePaddle/HALOps) · 组织维护 · 中文 README

**面向开发者的 LLM 推理高性能算子库**

ERNIE 团队开发的 LLM 推理算子库，基于 CUTLASS/CuTe 面向 SM100 架构构建，覆盖 Attention、MoE 与 MLA 热点路径；通过 PDL、多流重叠、算子融合与 MegaKernel 减少核间气泡。提供 GQA 注意力、FP8/FP4 多精度 GEMM、MegaKernel 稀疏 MLA 与低延迟解码算子。Python 3.10+、PyTorch 2.13+、CUDA 13.0+ 与 SM100 GPU 为必需条件，支持 wheel 安装或源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GQA 注意力：变长 prefill 与 paged-KV decode，支持 BF16/FP8 KV cache 与投机解码
- FP8 (MXFP8) 与 FP4 (NVFP4/MXFP4) block-scaled GEMM，覆盖 dense、batched 与 MoE 分组负载
- MegaKernel 稀疏 MLA，消除核间调度与中间显存往返
- 低并发解码场景的低延迟 GEMM、MegaLLMoE MegaKernel 与 One-Pass mHC

## 适用场景

- 为 SM100 GPU 上的 LLM 推理替换底层注意力与 GEMM 算子
- 在长上下文、小批量解码场景利用 SM100 算力与带宽
- 以 FP8/FP4 量化 GEMM 运行 dense 或 MoE 推理负载

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L13: HALOps (High-performance Accelerated LLM Operators) is a high-performance operator library for large language model
> L19: HALOps is designed from the ground up for the SM100 architecture. Built on CUTLASS / CuTe, it uses tcgen05, TMEM an

## 星数曲线

```mermaid
xychart-beta
    title "PaddlePaddle/HALOps 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-24"]
    y-axis "stars" 24 --> 29
    line [25, 26, 27, 28, 28]
```

2026-11-25 25 → 2026-12-24 28（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `ccd8e6fcfcf7` · [字段定义](../../DATASET.md)*
