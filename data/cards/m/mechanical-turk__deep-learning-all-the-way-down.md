# mechanical-turk/deep-learning-all-the-way-down

⭐ 13 · C++ · 推送 2026-11-16 · [GitHub](https://github.com/mechanical-turk/deep-learning-all-the-way-down) · [官网](https://www.youtube.com/playlist?list=PLZSg76FHvdTw) · 个人维护

**用现代 C++ 从零构建深度学习基础的教学系列**

一个配套 YouTube 视频的代码优先教学系列：从张量存储与反向模式自动微分出发，逐集构建到神经网络、MNIST 训练、性能工程、GPU 编程与自定义 CUDA 内核。每集以一个 Git commit 保存屏幕上的代码，代码自包含、仅依赖 C++ 标准库，用断言验证行为。README 明确说明这是教育性实现，而非生产框架。适合想理解深度学习框架内部数学与数据结构的学习者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 15 集课程，每集对应可检出的 Git commit 代码检查点
- 单文件 C++23 实现：张量、广播、反向模式 autograd、Linear/ReLU/Tanh 层
- 内置梯度下降、动量与 Adam 优化器及 MNIST 小批量训练示例
- 仅依赖 C++ 标准库，用 Clang 或 GCC 即可编译运行

## 适用场景

- 系统学习张量、计算图与反向传播的底层实现
- 配合视频系列逐集跟随代码并检出对应 commit 复现
- 了解框架内部的数学推导与 C++ 数据结构设计

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L1: Deep Learning, All the Way Down: deep learning from first principles in modern C++
> L7: This code-first series starts with tensor storage and automatic differentiation,
> L49: This is an educational implementation, not a production framework or an

## 星数曲线

```mermaid
xychart-beta
    title "mechanical-turk/deep-learning-all-the-way-down 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-02 13 → 2027-01-01 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `e14caf6590cc` · [字段定义](../../DATASET.md)*
