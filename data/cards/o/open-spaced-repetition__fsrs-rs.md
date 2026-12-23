# open-spaced-repetition/fsrs-rs

⭐ 482 · Rust · BSD-3-Clause · 推送 2026-12-21 · [GitHub](https://github.com/open-spaced-repetition/fsrs-rs) · [官网](https://crates.io/crates/fsrs) · 组织维护 · 中文 README

**给间隔重复应用提供 FSRS 算法的 Rust 实现（优化+调度）**

FSRS 间隔重复算法的 Rust 实现库，源自 MaiMemo 的 DHP 模型（DSR 模型变体）。提供三方面功能：从复习日志训练优化参数（compute_parameters，支持 FSRS-6/FSRS-7）、基于 MemoryState 生成复习调度、以及 Cost ADR 策略的单用户优化与离线模拟。提供 C/Python/Node.js/Dart/PHP 官方绑定；通过 CardPrefixes 支持线性内存的参数计算，现以标量与 SIMD 内核实现推理，无 Burn 依赖。仅排期需求的用户被指引改用其他轻量 crate 或绑定。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从复习日志优化 FSRS-6/FSRS-7 参数（compute_parameters）
- 基于 MemoryState 的复习调度功能
- Cost ADR 策略的单用户优化器与模拟器（CPU/Rayon）
- 提供 C/Python/NodeJS/Dart/PHP 五种语言绑定

## 适用场景

- 为记忆卡片应用集成 FSRS 调度算法
- 用用户复习历史训练个性化记忆参数
- 从现有 SM-2 数据迁移到 FSRS

## 场景标签

 · 领域:教育/记忆算法

## 证据(README 行号)

> L7: FSRS-rs is a Rust implementation of FSRS. It also provides simulation capabilities and basic scheduling functionalit
> L49: Feed the optimizer a vector of `FSRSItem` instances built from your review history; the returned parameters can the

## 星数曲线

```mermaid
xychart-beta
    title "open-spaced-repetition/fsrs-rs 星数(近 14 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-23"]
    y-axis "stars" 462 --> 483
    line [463, 464, 466, 467, 468, 471, 473, 474, 475, 477, 480, 481, 482, 482]
```

2026-11-24 463 → 2026-12-23 482（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `5e1cb0c22c79` · [字段定义](../../DATASET.md)*
