# CanReader/FastNN

⭐ 16 · Rust · MIT · 推送 2026-12-20 · [GitHub](https://github.com/CanReader/FastNN) · 个人维护

**Rust 单 crate 深度学习库：张量、autograd、训练与 CUDA 推理训练**

用 Rust 编写的深度学习库，提供带自动微分的张量、MLP/CNN/RNN/Transformer 所需的层与优化器、数据加载和可恢复的 checkpoint。CPU 开箱即用，加一个 feature flag 即编译 CUDA kernel 并经 cuBLAS 路由 matmul。通过 PyO3/maturin 提供 Python 绑定；每个反向规则用有限差分校验，每个 CUDA kernel 与 CPU 路径做一致性测试。当前为 0.x 版本，API 可能变动，计算仅支持 f32。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 无 tape 的 autograd：丢掉 loss 即释放计算图，无 requires_grad 与全局状态
- --features cuda 一键启用 GPU，CPU 构建只需 cargo
- Transformer 端到端：KV cache、temperature/top-k/top-p 采样与 beam search
- Safetensors 读写，F16/BF16 载入时加宽；checkpoint 含优化器状态

## 适用场景

- 在 Rust 中从零训练 MLP/CNN 等网络并保存可恢复的 checkpoint
- 从头训练小型 GPT 字符语言模型
- 用 Python 绑定做张量运算与训练实验
- 阅读单 crate 源码理解从 backward 到 kernel 的完整链路

## 场景标签

`模型训练` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L13: FastNN trains neural networks in Rust. It has tensors with automatic
> L16: the CPU out of the box and on NVIDIA GPUs with one feature flag.
> L35: - **GPU with one flag.** `--features cuda` compiles the kernels in this

## 星数曲线

```mermaid
xychart-beta
    title "CanReader/FastNN 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-05", "2026-12-29"]
    y-axis "stars" 11 --> 17
    line [12, 13, 16, 16]
```

2026-11-30 12 → 2026-12-29 16（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `fcaeeff436e5` · [字段定义](../../DATASET.md)*
