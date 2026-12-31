# ulmentflam/llm.mojo

⭐ 34 · Mojo · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/ulmentflam/llm.mojo) · 个人维护

**用 Mojo 手写 CUDA/Metal GPU 内核训练 GPT-2 的实现**

Andrej Karpathy llm.c 的 Mojo 移植，扩展了 @dorjeduck 的 llm.🔥 GPU 内核：在 NVIDIA GB10 上与 llm.c CUDA 路径达到 bf16 持平，在 Apple M4 Max 上比 PyTorch MPS bf16 快 1.71×，并支持 FP8/NVFP4 低精度训练。通过 git submodule 引入 llm.c 作为基准参照，`make verify` 对照 PyTorch 校验全部梯度张量与 loss 轨迹；使用 pixi 管理环境，make 驱动数据下载、训练与基准测试。可选启用 Muon 优化器、untied LM head、rotary 位置编码与 QK-norm（编译期 flag）。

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

- 手写 CUDA 与 Metal GPU 内核的纯 Mojo GPT-2 训练实现
- 支持 bf16/fp32 及 FP8 (e4m3/e5m2)、NVFP4 (e2m1) 低精度训练
- 可选 Muon 优化器（支持 ZeRO-1/2/3）与 AdamW 对比基准
- `make verify` 对照 PyTorch 校验梯度与 10 步 loss 轨迹

## 适用场景

- 在 Apple Silicon 或 NVIDIA GPU 上从头训练/微调 GPT-2 124M
- 对比不同优化器（Muon vs AdamW）的训练收敛表现
- 以 llm.c 为参照做跨框架训练数值正确性验证

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L1: # LLM.🔥
> L5: - On an NVIDIA GB10, it matches or beats llm.c's CUDA path at both training precisions (bf16 parity, fp32 ~7% faster
> L7: - It adds working FP8 (e4m3/e5m2) and NVFP4 (e2m1) low-precision training alongside bf16/fp32.

## 星数曲线

```mermaid
xychart-beta
    title "ulmentflam/llm.mojo 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-25", "2026-12-31"]
    y-axis "stars" 32 --> 35
    line [33, 34, 34]
```

2026-12-01 33 → 2026-12-31 34（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `c102c6116ad7` · [字段定义](../../DATASET.md)*
