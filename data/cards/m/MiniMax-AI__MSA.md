# MiniMax-AI/MSA

⭐ 444 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/MiniMax-AI/MSA) · 组织维护

**面向 NVIDIA SM100 的 FlashAttention 与稀疏 top-k 注意力内核库**

MiniMax 开源的注意力算子库，为 NVIDIA SM100 GPU 提供 dense FlashAttention 与稀疏 top-k 注意力内核，含稀疏 prefill、paged FP8 decode 与 FP4 索引器，支持 BF16/FP8/NVFP4/FP4。两个栈共享一个 Python 包：csrc 源码在首次导入时由 Jinja 模板 JIT 编译，CuTe-DSL 栈经 cute.compile 运行时编译；提供基准测试脚本与冒烟测试。要求 SM100 GPU、CUDA Toolkit、Python ≥3.10、Linux x86_64。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- dense FlashAttention 与稀疏 top-k 注意力内核（fmha_sm100 / sparse_topk_select）
- 支持 BF16/FP8/NVFP4/FP4 与 paged FP8 decode
- csrc 运行时 JIT 编译 + CuTe-DSL 运行时编译双栈共享一个 Python 包
- 附 TSV 输出的基准脚本与 pytest 冒烟测试

## 适用场景

- 在 SM100 GPU 上为推理/训练集成稀疏注意力内核
- 对 dense/paged/sparse attention 各精度做基准测试
- 通过 kernels 库从 Hugging Face Hub 直接加载内核

## 场景标签

 · 领域:AI 基础设施/模型推理内核

## 证据(README 行号)

> L14: **MSA** (`fmha_sm100`) ships dense FlashAttention and sparse top-k attention
> L26: |**CuTe-DSL**|`python/fmha_sm100/cute/`|Full sparse attention (forward + paged FP8 decode, BF16 / FP8 / NVFP4 / FP4

## 星数曲线

```mermaid
xychart-beta
    title "MiniMax-AI/MSA 星数(近 13 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-12-06", "2026-12-07"]
    y-axis "stars" 431 --> 445
    line [432, 436, 437, 438, 439, 440, 441, 440, 439, 440, 441, 444, 444]
```

2026-11-07 432 → 2026-12-07 444（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `b00f87702a4c` · [字段定义](../../DATASET.md)*
