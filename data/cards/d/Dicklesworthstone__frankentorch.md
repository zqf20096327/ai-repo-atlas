# Dicklesworthstone/frankentorch

⭐ 19 · Rust · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/Dicklesworthstone/frankentorch) · [官网](https://frankentorch.com) · 个人维护

**PyTorch 的内存安全 Rust 清室重实现，面向需要确定性训练的开发者**

以 Rust 从零重写 PyTorch，目标是成为行为可观测对齐的 drop-in 替代。项目由 12 个 crate 组成，覆盖张量核心、CPU 内核（含 AVX2/AVX-512-VNNI/NEON SIMD 路径）、确定性反向图执行、SGD/Adam/AdamW 优化器、数据加载与序列化等层。核心机制包括确定性自动微分契约（DAC）、严格/强化双兼容模式、差分一致性测试与基于 RaptorQ 的工件耐久性流水线。当前为 CPU 优先的垂直切片，Metal 后端处于发布准备阶段；要求 Rust 1.95+ 稳定工具链，nightly SIMD 为可选特性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 确定性自动微分契约（DAC）：可重放的梯度图执行与证据台账
- 12 个 Rust crate 覆盖内核、autograd、nn/optim/data 与一致性验证
- CPU 内核支持 x86_64 AVX2/AVX-512-VNNI 与 aarch64 NEON，带标量回退
- RaptorQ 支持的工件耐久性与失败取证流水线

## 适用场景

- 在不依赖 C++/Python 栈的 Rust 工程中进行张量计算与训练
- 需要对梯度执行结果做可复现审计的训练流程
- 用差分一致性测试验证与 PyTorch 的行为对齐

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L3:  FrankenTorch - memory-safe clean-room Rust reimplementation of PyTorch
> L35: - deterministic autograd, CPU kernels, serialization, conformance harnesses, and higher-level nn/optim/data layers 
> L59: - `crates/ft-autograd`: deterministic backward graph execution and gradient accumulation

## 星数曲线

```mermaid
xychart-beta
    title "Dicklesworthstone/frankentorch 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-09", "2026-12-14", "2026-12-25"]
    y-axis "stars" 16 --> 20
    line [17, 18, 19, 19]
```

2026-11-26 17 → 2026-12-25 19（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `f971a0a865f2` · [字段定义](../../DATASET.md)*
