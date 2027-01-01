# Entrolution/echidna

⭐ 11 · Rust · Apache-2.0 · 推送 2026-09-05 · [GitHub](https://github.com/Entrolution/echidna) · 个人维护

**Rust 高性能自动微分库：多模式求导与梯度计算**

Rust 生态中的自动微分库，提供前向模式（对偶数/JVP）、反向模式（Adept 风格双栈 tape）、字节码图模式 AD（记录一次多次求值，带 CSE/DCE/常量折叠）、Taylor 模式高阶导数、稀疏 Jacobian/Hessian、非光滑 AD、梯度检查点、随机 Taylor 导数估计器及 GPU 批量求值。通过 Cargo 添加依赖即可使用，GPU 加速分 wgpu（Metal/Vulkan/DX12）与 CUDA 两类 feature，CUDA 编译需本机安装 CUDA toolkit。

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

- 前向/反向/Taylor 多种 AD 模式，支持任意阶可组合类型嵌套
- 字节码 tape 支持稀疏 Jacobian/Hessian 自动稀疏检测与图着色
- wgpu 与 CUDA 两种 GPU 后端批量求值，CUDA 支持 f64
- STDE 随机导数估计器与 Laplacian/Hessian 对角等算子估计

## 适用场景

- 科学计算中计算函数的梯度、Jacobian 与 Hessian
- 物理仿真与 PDE 求解中估计 Laplacian 等微分算子
- Rust 项目中为优化/拟合流程接入 L-BFGS、Newton 等求解器
- 在 GPU 上批量执行梯度与稀疏 Jacobian 计算

## 场景标签

 · 领域:科学计算/机器学习基础设施

## 证据(README 行号)

> L10: A high-performance automatic differentiation library for Rust.
> L17: - **GPU acceleration** -- wgpu (Metal/Vulkan/DX12) and CUDA batch evaluation, including GPU-accelerated STDE

## 星数曲线

```mermaid
xychart-beta
    title "Entrolution/echidna 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-27", "2027-01-01"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-21 10 → 2027-01-01 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `b2b6bd43551a` · [字段定义](../../DATASET.md)*
