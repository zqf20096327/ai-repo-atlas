# dexmac221/C64AIToolChain

⭐ 30 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/dexmac221/C64AIToolChain) · 个人维护

**把 C64/C128 开发工具链用作 AI Agent 的创造性基准**

面向 AI Agent 的 Commodore 64/128 开发工作区：Agent 被放入带有 cc65 交叉编译器和可通过 socket 驱动的 VICE 模拟器的环境中，按规则用 C 与 6502 汇编设计、构建、试玩并交付游戏。验证机制包括读取屏幕 RAM 与计数器、demo bot 通过内存映射输入字节操控游戏，以及 Python 逐字节比对渲染器和视觉校验。预编译 .prg 文件可直接在 VICE 加载；固件部分为 GPL 3，其余 MIT。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent 通过 socket 驱动 VICE 模拟器进行试玩与测量
- 多模态验证：屏幕 RAM 读取、RAM 计数器、Python 视觉校验
- 包含多款由不同模型生成的游戏展示（含预编译 .prg）
- 与 ARC-AGI/SWE-bench/HumanEval 等基准对比定位

## 适用场景

- 评估 AI Agent 在长周期、多约束系统中的自主开发能力
- 为 Agent 提供需要迭代调试与测量的创造性任务环境
- 研究模型在 6502 汇编与硬件约束下的系统编程表现

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: **C64AIToolChain** is a Commodore 64 development toolchain designed as a **creative benchmark for AI agents**. An ag
> L15: This tests sustained, multi-domain autonomous problem-solving: game design, systems programming, hardware constrain

## 星数曲线

```mermaid
xychart-beta
    title "dexmac221/C64AIToolChain 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-02", "2026-12-22"]
    y-axis "stars" 28 --> 31
    line [29, 30, 30]
```

2026-11-23 29 → 2026-12-22 30（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 low · 依据 README sha `d9f6c4f7c9dd` · [字段定义](../../DATASET.md)*
