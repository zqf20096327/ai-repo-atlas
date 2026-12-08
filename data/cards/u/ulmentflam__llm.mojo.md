# ulmentflam/llm.mojo

⭐ 33 · Mojo · MIT · 推送 2026-11-17 · [GitHub](https://github.com/ulmentflam/llm.mojo) · 个人维护

**纯 Mojo 实现的 GPT-2 训练器，含手写 CUDA/Metal GPU 内核**

Karpathy llm.c 的 Mojo 移植，在 NVIDIA GPU 上以手写 CUDA 内核达到 llm.c bf16 持平，在 Apple Silicon 上通过 Metal 内核运行，并提供 FP8/NVFP4 低精度训练路径。验证机制包括 make verify 对照 PyTorch 逐梯度张量与 loss 轨迹检查、与 llm.c 同批次同随机序列的对照训练。安装经 pixi 环境管理，训练数据与预训练权重需单独 make data 下载。可选支持 Muon 优化器、ZeRO 分布式、解绑 LM head 与 RoPE 等构建选项。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 手写 CUDA 与 Metal GPU 内核，NVIDIA GB10 上 bf16 与 llm.c 持平
- 支持 FP8 (e4m3/e5m2) 与 NVFP4 (e2m1) 低精度训练
- make verify 对照 PyTorch 校验每个梯度张量与 loss 轨迹
- 可选 Muon 优化器、ZeRO-1/2/3、解绑 LM head、RoPE 等构建选项

## 适用场景

- 在 Apple Silicon 上以 Mojo/Metal 训练 GPT-2
- 复现并与 llm.c 做同条件训练对照
- 实验 Muon 优化器与低精度训练配方

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L1: # LLM.🔥
> L5: - On an NVIDIA GB10, it matches or beats llm.c's CUDA path at both training precisions (bf16 parity, fp32 ~7% faster
> L7: - It adds working FP8 (e4m3/e5m2) and NVFP4 (e2m1) low-precision training alongside bf16/fp32.

## 星数曲线

```mermaid
xychart-beta
    title "ulmentflam/llm.mojo 星数(近 5 点)"
    x-axis ["2026-11-08", "2026-11-11", "2026-11-20", "2026-11-22", "2026-12-08"]
    y-axis "stars" 29 --> 34
    line [30, 31, 32, 33, 33]
```

2026-11-08 30 → 2026-12-08 33（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `f9cc5357d192` · [字段定义](../../DATASET.md)*
