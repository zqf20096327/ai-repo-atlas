# hbofz/NeSLE

⭐ 37 · Python · MIT · 推送 2026-11-11 · [GitHub](https://github.com/hbofz/NeSLE) · [官网](https://github.com/hbofz/NeSLE/tree/main/docs) · 个人维护

**把 NES 模拟器跑进 CUDA 内核，为 RL 训练提供 GPU 并行环境**

NeSLE 将完整 NES 硬件（6502 CPU、PPU、总线）实现为 CUDA 内核，每线程运行一台主机，观测数据留在 GPU 上，供强化学习训练循环使用。提供与 Stable-Baselines3 兼容的 VecEnv、GPU 内 PPO 训练脚本、8 个世界的存档状态即时重置、GPU 内奖励塑形与 Mario RAM 解析。需 CUDA GPU、CUDA Toolkit 12.x、Python 3.10+ 与 C++20 编译器，从源码 pip 安装；仅支持 Mapper 0/2/34/94，不含 ROM，需用户自备合法 ROM，Windows 训练吞吐受限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单个 CUDA 内核运行数千台 NES 主机，观测不出 GPU
- Stable-Baselines3 兼容 VecEnv，可接入现有 RL 代码
- 内置 8 个世界的存档状态实现即时重置
- GPU 内奖励塑形与 Mario RAM 解析

## 适用场景

- 大规模并行环境训练 PPO 智能体玩 Super Mario Bros.
- 替代 CPU 模拟器栈，缩短 RL 循环等待模拟器的耗时
- 在单张 GPU 上进行数千至数万环境的并行仿真实验

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L5: NeSLE runs the whole NES (6502 CPU, PPU, bus) inside a CUDA kernel, one thread
> L33: - **Stable-Baselines3 compatible** `VecEnv`, drops into existing code.
> L39: Needs a CUDA GPU, CUDA Toolkit 12.x, Python 3.10+, and a C++20 compiler.

## 星数曲线

```mermaid
xychart-beta
    title "hbofz/NeSLE 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-28", "2026-12-29"]
    y-axis "stars" 35 --> 38
    line [36, 37, 37]
```

2026-11-30 36 → 2026-12-29 37（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `c296bd3c81a6` · [字段定义](../../DATASET.md)*
