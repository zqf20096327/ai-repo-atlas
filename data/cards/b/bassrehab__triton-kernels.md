# bassrehab/triton-kernels

⭐ 44 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/bassrehab/triton-kernels) · 个人维护

**为 LLM 推理提供 OpenAI Triton 实现的 GPU 算子库**

用 OpenAI Triton 实现 Transformer 推理常用算子：RMSNorm、融合残差 RMSNorm、SwiGLU、INT8/W4A16 GEMM、融合 MoE dispatch、RoPE+KV-cache 追加、paged KV-cache decode attention。每个算子附带 roofline 分析与 A100 基准数据，四个内核发布于 Hugging Face Kernel Hub 可免安装加载。README 明确声明定位为教学用途、非生产就绪，生产场景建议 FlashAttention、vLLM 或 TensorRT-LLM。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 8 个 Triton 推理内核，含融合 MoE dispatch 与 paged KV-cache attention
- 每个内核附带 roofline 分析文档解释优化原理
- 四个内核发布于 Hugging Face Kernel Hub，可免安装直接加载
- 跨平台：NVIDIA A100 与 AMD MI300X（ROCm 后端）验证

## 适用场景

- 学习 GPU 算子融合与量化的底层优化原理
- 为现有模型替换 RMSNorm/SwiGLU/Linear 模块做推理加速
- 在 NVIDIA 与 AMD GPU 上运行跨平台 Triton 内核
- 查阅 MoE dispatch 与 KV cache 量化的基准数据

## 场景标签

`推理引擎` `模型量化` `教程课程` · 领域:学习与行业

## 证据(README 行号)

> L11: High-performance GPU kernels for LLM inference, implemented in OpenAI Triton.
> L13: This repository provides educational, well-documented implementations of common transformer operations optimized fo
> L185: - **Not production-ready**: These are educational implementations. For production, consider FlashAttention, vLLM, 

## 星数曲线

```mermaid
xychart-beta
    title "bassrehab/triton-kernels 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-10", "2027-01-02"]
    y-axis "stars" 43 --> 46
    line [45, 44, 44]
```

2026-12-04 45 → 2027-01-02 44（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `ec55478b30c1` · [字段定义](../../DATASET.md)*
