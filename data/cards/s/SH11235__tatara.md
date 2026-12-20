# SH11235/tatara

⭐ 10 · Rust · MIT · 推送 2026-12-19 · [GitHub](https://github.com/SH11235/tatara) · 个人维护

**面向将棋开发者的 Rust NNUE 评估网络 GPU 训练器**

用 Rust 编写的将棋 NNUE（高效可更新神经网络）评估网络训练器：训练器、数据管线与 CUDA Driver API 运行时为 Rust 实现，GPU 后端以 NVCC 编译手写融合 CUDA C++ 内核并嵌入 fat binary；另提供 cuda-oxide Rust→PTX 后端作为可选对照。支持 LayerStack 与 Simple 两种架构、五种输入特征集，输出可被 rshogi 引擎加载的量化 .bin 网络并支持与 YaneuraOu 格式互转。仅支持 NVIDIA CUDA，AMD/ROCm 明确不在范围内。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- NVCC 编译手写融合 CUDA C++ 内核的 native 后端与 cuda-oxide Rust→PTX 对照后端
- LayerStack / Simple 两种架构与五种输入特征集（默认 halfka-hm-merged）
- 导出量化 .bin，可经 net_to_yo / net_from_yo 与 YaneuraOu 格式互转
- 支持 FP16/TF32 优化、QAT、学习率调度与 checkpoint 恢复

## 适用场景

- 在 NVIDIA GPU 上训练将棋引擎用的 NNUE 评估网络
- 基于教师数据（PSV 格式）训练并导出量化 .bin 网络
- 与 YaneuraOu LayerStack 网络做格式转换

## 场景标签

`模型训练` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L7: **A fast Rust trainer for shogi NNUE evaluation networks.**
> L9: tatara trains shogi NNUE (Efficiently Updatable Neural Network) evaluation
> L10: networks on NVIDIA GPUs. The trainer, data pipeline, and CUDA Driver API runtime
> L75: > **NVIDIA only** — both GPU backends target NVIDIA CUDA; ROCm / AMD is out of

## 星数曲线

```mermaid
xychart-beta
    title "SH11235/tatara 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-20"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-12 10 → 2026-12-20 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `e60f5c0d14f1` · [字段定义](../../DATASET.md)*
