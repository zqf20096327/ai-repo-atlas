# NVIDIA/warp

⭐ 7,416 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/NVIDIA/warp) · [官网](https://nvidia.github.io/warp/stable/) · 组织维护

**给仿真/机器人/ML 开发者的 GPU 可微分 Python 核框架**

Warp 将普通 Python 函数 JIT 编译为可在 CPU 或 GPU 上运行的 kernel，提供物理仿真、机器人学、几何处理等领域的原语集合，kernel 可微分并可与 PyTorch、JAX、Paddle 组成机器学习管线。通过 PyPI 以 warp-lang 包分发，支持 Windows/Linux（CUDA 加速）与 macOS（仅 CPU），要求 Python 3.11+；示例覆盖流体、FEM、优化与 tile GPU 编程，并托管可在 Colab 打开的教程笔记本。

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

- Python 函数 JIT 编译为 CPU/GPU kernel
- kernel 可微分，接入 PyTorch/JAX/Paddle 机器学习管线
- 提供物理仿真、机器人、几何处理原语与多类示例（流体/FEM/优化/tile）
- 教程笔记本可在 Colab 打开

## 适用场景

- 编写 GPU 加速的物理仿真（粒子、流体、接触）
- 把可微分仿真嵌入机器学习训练管线
- 学习 tile-based GPU 编程与几何处理

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L12: Warp is a Python framework for GPU-accelerated simulation, robotics, and machine learning. Warp takes
> L16: and more. Warp kernels are differentiable and can be used as part of machine-learning pipelines

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/warp 星数(近 26 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 7215 --> 7432
    line [7233, 7285, 7300, 7306, 7312, 7314, 7317, 7321, 7325, 7332, 7335, 7337, 7338, 7345, 7355, 7361, 7365, 7369, 7374, 7379, 7388, 7393, 7406, 7410, 7414, 7414]
```

2026-11-07 7,233 → 2026-12-08 7,414（+181）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `ec82da94197b` · [字段定义](../../DATASET.md)*
