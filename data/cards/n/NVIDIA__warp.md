# NVIDIA/warp

⭐ 9,069 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/NVIDIA/warp) · [官网](https://nvidia.github.io/warp/stable/) · 组织维护

**面向仿真、机器人与机器学习的 Python GPU 加速框架**

NVIDIA 开发的 Python 框架，将普通 Python 函数 JIT 编译为可在 CPU 或 GPU 上运行的内核代码，提供物理仿真、机器人、几何处理等领域的原语集。内核可微分，可接入 PyTorch、JAX、Paddle 等框架参与机器学习流水线。通过 PyPI 发布 wheel，支持 Windows/Linux/macOS；CUDA 加速需 Turing 或更新架构 GPU 与 R580 系列以上驱动；另提供示例目录、Colab 教程笔记本与从源码构建路径。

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

- Python 函数 JIT 编译为 CPU/GPU 内核
- 内核可微分，支持 PyTorch/JAX/Paddle 互操作
- 含物理仿真、几何处理、FEM、优化、tile 编程示例
- 提供 Colab 教程笔记本与源码构建

## 适用场景

- 编写百万粒子级的 GPU 物理仿真
- 构建可微仿真并接入深度学习训练流水线
- 学习基于 tile 的 GPU 并行编程
- 处理网格、等值面等几何计算任务

## 场景标签

 · 领域:仿真/机器学习框架

## 证据(README 行号)

> L12: Warp is a Python framework for GPU-accelerated simulation, robotics, and machine learning. Warp takes
> L16: and more. Warp kernels are differentiable and can be used as part of machine-learning pipelines
> L17: with frameworks such as PyTorch, JAX and Paddle.

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/warp 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 7226 --> 9170
    line [7388, 7393, 7406, 7410, 7414, 7416, 7431, 7435, 7440, 7441, 7444, 7449, 7455, 7462, 7469, 7473, 7478, 7482, 7483, 7491, 7495, 7499, 7576, 7980, 8989, 9008, 9008]
```

2026-12-03 7,388 → 2027-01-02 9,008（+1,620）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `b6d8af7f4590` · [字段定义](../../DATASET.md)*
