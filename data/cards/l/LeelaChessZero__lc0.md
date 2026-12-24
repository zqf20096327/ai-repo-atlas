# LeelaChessZero/lc0

⭐ 3,339 · C++ · GPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/LeelaChessZero/lc0) · [官网](https://lczero.org/) · 组织维护

**为国际象棋对弈者提供神经网络引擎，GPU 加速运行 LeelaChessZero 网络**

Lc0 是符合 UCI 协议的国际象棋引擎，通过神经网络计算走法，运行 LeelaChessZero 项目的网络权重。面向棋手与参与训练对局的社区成员。构建采用 Meson + Ninja，需 C++20 编译器；后端可选 CUDA（可选 cuDNN）、AMD ROCm/HIP、多种 onnxruntime 执行提供者、Apple Metal、SYCL（实验性）以及 OpenBLAS/DNNL 的 CPU 路径。Linux/macOS 用 build.sh 从源码构建，Windows 用 build.cmd；v0.32.0 起在 release 页提供预编译版本；运行还需下载神经网络权重文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- UCI 协议兼容的神经网络国际象棋引擎
- GPU 后端覆盖 CUDA/cuDNN、ROCm/HIP、onnxruntime、Metal、实验性 SYCL
- CPU 可经 OpenBLAS、DNNL 或 Mac Accelerate 运行
- 提供 Python bindings（README 末节提及）

## 适用场景

- 在支持 UCI 的国际象棋 GUI 中接入引擎对弈
- 用 GPU 加速分析棋局
- 为 LeelaChessZero 项目生成自对弈训练对局

## 场景标签

 · 领域:游戏/棋类 AI

## 证据(README 行号)

> L6: Lc0 is a UCI-compliant chess engine designed to play chess via neural network, specifically those of the LeelaChessZ
> L41: Backend support includes (in theory) any CBLAS-compatible library for CPU usage, but OpenBLAS or Intel's DNNL are t

## 星数曲线

```mermaid
xychart-beta
    title "LeelaChessZero/lc0 星数(近 26 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 3290 --> 3342
    line [3294, 3295, 3296, 3295, 3296, 3299, 3303, 3304, 3305, 3306, 3309, 3310, 3312, 3317, 3320, 3321, 3325, 3327, 3328, 3329, 3332, 3333, 3335, 3337, 3338, 3338]
```

2026-11-25 3,294 → 2026-12-24 3,338（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `d1670289cf99` · [字段定义](../../DATASET.md)*
