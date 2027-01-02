# Witek902/Caissa

⭐ 125 · C++ · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Witek902/Caissa) · 个人维护

**面向棋手/开发者的 C++ NNUE 国际象棋引擎**

从零用 C++ 编写的 UCI 兼容国际象棋引擎，MIT 许可。采用自定义 NNUE 风格神经网络评估（在 20.5+ 亿自对弈局面训练），支持常规棋、FRC 与 DFRC 变体、Syzygy 残局库（至 7 子）、多线程与 MultiPV 搜索。提供各 CPU 架构预编译可执行文件，也可用 Makefile 或 CMake 从源码编译；网络文件构建时自动下载。运行于任何 UCI 兼容棋类 GUI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自定义 NNUE 评估网络，训练于 20.5+ 亿自对弈局面
- 支持 Syzygy 残局表库（最多 7 子）与 FRC/DFRC 变体
- 多线程搜索、MultiPV、置换表与大页内存优化
- 提供 AVX-512/AVX2/BMI2/NEON 等多种 CPU 架构变体

## 适用场景

- 在 UCI 兼容棋类 GUI 中进行人机对弈或引擎对局
- 分析棋局多分支变化与胜负概率（WDL）
- 在国际象棋引擎评级列表中参与测试

## 场景标签

 · 领域:游戏/棋类 AI

## 证据(README 行号)

> L13: **Caissa** is a strong, UCI-compatible chess engine written from scratch in C++ since early 2021 by Michał Witanows
> L56: - ✅ **Neural Network Evaluation** — custom NNUE-style evaluation, see Neural Network
> L87: `(32×768 + 59808 threats + 4560 pawn pairs → 768) × 2 → 16 → 32 → 1` — dual-perspective feature transformer (one ac

## 星数曲线

```mermaid
xychart-beta
    title "Witek902/Caissa 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-28", "2027-01-01", "2027-01-02"]
    y-axis "stars" 121 --> 126
    line [122, 123, 124, 125, 125]
```

2026-12-04 122 → 2027-01-02 125（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `8825f11e4542` · [字段定义](../../DATASET.md)*
