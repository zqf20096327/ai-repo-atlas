# ulmentflam/llm.mojo

⭐ 34 · Mojo · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/ulmentflam/llm.mojo) · 个人维护

**用 Mojo 与手写 CUDA/Metal 内核训练 GPT-2 的开源实现**

移植自 Karpathy 的 llm.c，在 Mojo 中实现 GPT-2 训练，GPU 内核为手写 CUDA 与 Metal；在 NVIDIA GB10 上达到 llm.c CUDA 路径 bf16 精度对齐，在 Apple M4 Max 上比 PyTorch MPS bf16 快 1.71×（作者自述）。支持 bf16/fp32 及 FP8、NVFP4 低精度训练，提供 make 驱动的安装、数据下载、验证（make verify 对比 PyTorch 梯度）与训练命令；将 llm.c 作为 git submodule 用于基准对比，并支持 AdamW/Muon 优化器、ZeRO-1/2/3 与多种日志格式。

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

- 手写 CUDA 与 Metal GPU 内核，Mojo 实现，对标 llm.c
- 支持 FP8 (e4m3/e5m2)、NVFP4 (e2m1) 低精度训练
- make verify 对每个梯度张量与 10 步 loss 轨迹对照 PyTorch
- 支持 Muon 优化器、ZeRO-1/2/3、Rotary/QK-norm 等可选构建旗标

## 适用场景

- 在 Apple Silicon 或 NVIDIA GPU 上从零训练/复现 GPT-2
- 与 llm.c、PyTorch MPS 做同批次训练基准对比
- 实验 Muon 优化器与低精度训练配方

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L3: This is my port of Andrej Karpathy's llm.c, extending the GPU kernels of @dorjeduck's llm.🔥 in honor of Mojo's v1.0.
> L5: - On an NVIDIA GB10, it matches or beats llm.c's CUDA path at both training precisions (bf16 parity, fp32 ~7% faster
> L92: make train

## 星数曲线

```mermaid
xychart-beta
    title "ulmentflam/llm.mojo 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-25", "2027-01-02"]
    y-axis "stars" 32 --> 35
    line [33, 34, 34]
```

2026-12-03 33 → 2027-01-02 34（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `5e4f0c245e0a` · [字段定义](../../DATASET.md)*
