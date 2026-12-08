# Tencent-Hunyuan/FlashTopK

⭐ 65 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/Tencent-Hunyuan/FlashTopK) · [官网](https://arxiv.org/abs/2610.32057) · 组织维护 · 中文 README

**面向稀疏注意力训练与推理的快速精确融合 top-k 选择 CUDA 内核**

FlashTopK 是用于学习型稀疏注意力的快速、精确且确定性的融合 top-k 选择内核，覆盖训练与推理两个阶段。提供 Python API（select/Selector/自定义 op）、上下文并行兼容的阈值采样机制，以及未命中行的 GPU 重打分保证精确性。基于 Triton 与 CuTe DSL 实现，首次调用需约 15 秒内核编译，可用 Selector.plan() 预编译。以 PyPI 包与源码安装提供， Apache 2.0 许可，来自腾讯混元与爱丁堡大学的 HyScale 项目。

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

- 精确且确定性的 top-k 选择：未命中阈值行在 GPU 上重打分，并列取最小 key 索引
- 自适应 key 剪枝按调用决定是否按分数上界跳过 key，对训练后与未训练 indexer 均有效
- 上下文并行兼容：阈值来自各自行自身窗口的跨步采样，无需跨 rank 选择
- 提供 torch.compile 兼容的自定义 op 与 packed 序列的因果窗口工具

## 适用场景

- 长上下文 LLM 训练中稀疏注意力 indexer 的 top-k 选择加速
- 学习型稀疏注意力的推理 prefill 提速
- 需要确定性 top-k 结果的分布式训练场景（上下文并行）

## 场景标签

`模型训练` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: FlashTopK is a fast, exact and deterministic fused top-k selection kernel for learned sparse attention, in both trai
> L30: FlashTopK needs Python 3.10+, PyTorch 2.6+, Triton 3.3+ and CuTe DSL (`nvidia-cutlass-dsl`) 4.5+. SM100 GPUs also n
> L33: pip install flashtopk       # torch >= 2.6, triton >= 3.3, nvidia-cutlass-dsl >= 4.5, apache-tvm-ffi

## 星数曲线

```mermaid
xychart-beta
    title "Tencent-Hunyuan/FlashTopK 星数(近 19 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 5 --> 70
    line [10, 13, 15, 16, 19, 30, 42, 51, 52, 55, 57, 58, 60, 61, 62, 63, 64, 65, 65]
```

2026-11-08 10 → 2026-12-08 65（+55）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `ac3a0a867fd3` · [字段定义](../../DATASET.md)*
