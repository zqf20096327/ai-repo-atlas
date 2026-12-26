# ulmentflam/llm.mojo

⭐ 34 · Mojo · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/ulmentflam/llm.mojo) · 个人维护

**纯 Mojo 手写 GPU 内核的 GPT-2 训练器**

对 Karpathy llm.c 的 Mojo 移植，含手写 CUDA 与 Metal GPU 内核，用于从零训练 GPT-2。在 NVIDIA 上达到 llm.c bf16 同等精度（fp32+TF32 约 7% 更快），Apple Silicon 上比 PyTorch MPS bf16 快 1.71×（自述 MLX 更快）。支持 FP8/NVFP4 低精度训练、Muon 优化器、ZeRO-1/2/3、可选拆分 LM 头与 RoPE。以 Makefile+Pixi 环境安装，从源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 手写 CUDA 与 Metal GPU 内核，训练 GPT-2
- 支持 FP8 (e4m3/e5m2) 与 NVFP4 低精度训练
- Muon 优化器（可配 ZeRO-1/2/3）与 AdamW 对照基准
- `make verify` 对每个梯度张量与 PyTorch 校验

## 适用场景

- 在 Apple Silicon / NVIDIA GPU 上复现 GPT-2 训练基准
- 研究低精度（FP8/NVFP4）训练行为
- 对比 Muon 与 AdamW 的收敛与吞吐

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L3: This is my port of Andrej Karpathy's llm.c, extending the GPU kernels of @dorjeduck's llm.🔥 in honor of Mojo's v1.0.
> L5: - On an NVIDIA GB10, it matches or beats llm.c's CUDA path at both training precisions (bf16 parity, fp32 ~7% faster

## 星数曲线

```mermaid
xychart-beta
    title "ulmentflam/llm.mojo 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-25", "2026-12-26"]
    y-axis "stars" 32 --> 35
    line [33, 34, 34]
```

2026-11-27 33 → 2026-12-26 34（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `afef7a9cc4bc` · [字段定义](../../DATASET.md)*
