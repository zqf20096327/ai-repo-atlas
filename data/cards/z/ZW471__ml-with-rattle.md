# ZW471/ml-with-rattle

⭐ 9 · Rust · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/ZW471/ml-with-rattle) · [官网](https://zw471.github.io/ml-with-rattle/) · 组织维护

**用 Rattle 验证语言构建的机器学习库：张量/自动微分/CUDA**

以 Anthropic 的 Rattle 语言（Rust 方言、带依赖类型与验证后端）从零实现的机器学习库，包含四个 crate：rt_tensor（f32 张量、SIMD/cuBLAS 内核）、rt_nn（arena 式自动微分与层）、rt_plot（绘图与 PNG 编码）、rt_data（RTD 张量格式与 MNIST 导入），外加约 1000 行 CUDA/cuBLAS C shim 和七个示例（流匹配 ViT、字符级 GPT 等），每个示例配有 PyTorch 孪生实现用于对比。构建时启用编译器与 AnTT 证明检查器，证明 Rattle 代码无未定义行为；README 面向编码 agent 提供 AGENTS.md 阅读地图，欢迎 agent 贡献。梯度最坏情形误差界仅覆盖 CPU 路径且仅对小图有意义。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 构建时经 Rattle 编译器与 AnTT 证明检查器验证无未定义行为
- rt_tensor/rt_nn/rt_plot/rt_data 四 crate：张量、自动微分、绘图、数据格式
- 七个示例含流匹配训练的 ViT、字符级 GPT，均配 PyTorch 孪生对比实现
- CPU（8-lane SIMD、fork-join）与 CUDA（cuBLAS、缓存分配器）双路径

## 适用场景

- 在验证内存安全的代码库上训练小型深度学习模型
- 为 PyTorch 中的越界、溢出等失效模式提供编译期排除的对照实现
- 让编码 agent 阅读和扩展一个小型可通读的 ML 库

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L5:  A proved machine-learning library, built with Rattle,
> L40: This repository is that library, built from scratch and small enough to read in an afternoon: a tiny
> L45: - **`rt_tensor`, a simplified torch core.** f32 tensors of up to four dimensions on the CPU or a CUDA

## 星数曲线

```mermaid
xychart-beta
    title "ZW471/ml-with-rattle 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 10
    line [3, 8, 9, 9]
```

2026-12-21 3 → 2026-12-31 9（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `e0b4b6662cd1` · [字段定义](../../DATASET.md)*
