# SnowballSH/Avalanche

⭐ 114 · Zig · GPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/SnowballSH/Avalanche) · [官网](https://avalanche.snowballsh.com) · 个人维护 · 中文 README

**为国际象棋棋手提供基于 NNUE 的 UCI 引擎**

以 Zig 编写的 UCI 国际象棋引擎，需配合 UCI 兼容 GUI 使用。评估采用 NNUE 神经网络，网络通过自我对弈生成数据并经强化学习训练，多代网络以中文代号命名；另有 HCE 仅在残局将杀时启用。支持 Chess960、MultiPV、Syzygy 残局库、强度限制等功能。构建仅依赖 Zig 0.17.0，发布二进制按 CPU 指令集分级提供（含 wasm）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- NNUE 评估，网络全部由自我对弈数据强化学习训练
- 支持 Chess960、MultiPV、Syzygy 残局库与 UCI_LimitStrength 强度限制
- 发布二进制按 x86_64 v1-v3/AVX-512 与 aarch64 等指令集分级
- 纯 Zig 实现，构建无第三方依赖

## 适用场景

- 在 UCI 兼容 GUI（如国际象棋分析界面）中接入对弈或分析
- 在树莓派、Apple Silicon 等不同 CPU 平台运行引擎
- 研究自对弈数据生成与 NNUE 训练流程（docs/DATAGEN.md、docs/NNUE.md）

## 场景标签

 · 领域:游戏/棋类引擎

## 证据(README 行号)

> L5: Avalanche is a strong UCI chess engine written in Zig.
> L23: Avalanche was one of the earliest adopters of the **NNUE** (Efficiently Updatable Neural Network) technology for it
> L71: Avalanche follows the UCI protocol and is not a full chess application. You should use Avalanche with a UCI-compati

## 星数曲线

```mermaid
xychart-beta
    title "SnowballSH/Avalanche 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 113 --> 115
    line [114, 114]
```

2026-12-04 114 → 2027-01-02 114（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `f1ed929399fc` · [字段定义](../../DATASET.md)*
