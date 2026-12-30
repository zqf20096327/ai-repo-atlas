# dddimcha/embodiOS

⭐ 17 · C · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/dddimcha/embodiOS) · 个人维护

**机器人为本的裸机内核：单板上共同运行本地 LLM 与电机控制**

面向机器人团队的裸金属内核，用于验证控制器与本地 AI 模型能否共享同一块板。在 QEMU 中直接启动（x86-64/ARM64），提供三个实验：暂停模型请求期间统计模拟电机控制循环 tick、测量定时器间隔抖动（p99/最大迟到）、用脚本化 EMG 信号测试收缩/释放判别。推理本地运行、无需网络。自述为研究软件，仅限仿真与台架使用，未声称满足全部实时截止期，首个硬件目标为 Raspberry Pi 4。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 在首 token 回调中暂停生成并统计控制循环 tick 的 motor probe 实验
- 模拟 PID 基线的 p99 与最大迟到定时器抖动测量
- 合成 EMG 信号的收缩/释放判别与检测延迟输出
- x86-64 与 ARM64，QEMU 直接启动，本地推理无网络

## 适用场景

- 评估控制循环与本地 LLM 共板运行时的实时性影响
- 在 QEMU 中复现定时抖动与恢复行为的回归测试
- 机器人手/夹爪选型前对比共板与分离方案的台架实验

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: A bare-metal kernel for robotics teams testing whether a controller and a local AI model can share one board.
> L7: A gripper needs to respond when you let go, even if a model is halfway through a reply. With embodiOS you can pause 
> L29: The kernel loads SmolLM, starts a simulated motor loop and pauses generation in the first token callback for 500 ms

## 星数曲线

```mermaid
xychart-beta
    title "dddimcha/embodiOS 星数(近 6 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-19", "2026-12-25", "2026-12-28", "2026-12-30"]
    y-axis "stars" 12 --> 18
    line [13, 14, 15, 16, 17, 17]
```

2026-12-01 13 → 2026-12-30 17（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `61b9dde43ccb` · [字段定义](../../DATASET.md)*
