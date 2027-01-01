# LaurentMazare/tch-rs

⭐ 5,539 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/LaurentMazare/tch-rs) · 个人维护

**为 Rust 开发者提供 PyTorch C++ API 的绑定库**

tch-rs 是对 PyTorch C++ API（libtorch）的 Rust 薄封装，目标是在 Rust 中尽可能贴近原始 C++ API，并在其上发展更符合 Rust 习惯的绑定。提供张量操作、自动微分、nn 模块（如 VarStore、SGD/Adam 优化器）等能力，附带的示例覆盖梯度下降训练、MNIST 神经网络、预训练 ResNet 图像分类、safetensors 权重导入、char-rnn、风格迁移、强化学习、GPT 与 Stable Diffusion 实现等。运行依赖 libtorch v2.16.0，可通过系统安装、Python PyTorch 安装或下载预编译二进制提供，并支持 CUDA 与静态链接配置。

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

- 封装 libtorch C++ API，提供张量、自动微分与 nn 模块
- 支持通过 safetensors 导入 PyTorch 预训练权重
- 支持 CUDA（cu117 预编译版本）与静态链接（LIBTORCH_STATIC）
- 附 char-rnn、GPT、Stable Diffusion、强化学习等多个示例

## 适用场景

- 在 Rust 项目中进行张量计算与神经网络训练
- 用 Rust 加载并运行 Python 训练好的模型（含 TorchScript 部署）
- 为 Rust 生态开发更上层的深度学习封装库

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L2: Rust bindings for the C++ api of PyTorch. The goal of the `tch` crate is to
> L97: This crate provides a tensor type which wraps PyTorch tensors. Here is a minimal
> L109: PyTorch provides automatic differentiation for most tensor operations

## 星数曲线

```mermaid
xychart-beta
    title "LaurentMazare/tch-rs 星数(近 15 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-24", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 5520 --> 5541
    line [5521, 5522, 5523, 5525, 5526, 5527, 5530, 5531, 5532, 5535, 5536, 5537, 5539, 5540, 5539]
```

2026-12-02 5,521 → 2027-01-01 5,539（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `f687380fd68f` · [字段定义](../../DATASET.md)*
