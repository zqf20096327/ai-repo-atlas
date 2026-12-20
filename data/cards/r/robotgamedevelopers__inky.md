# robotgamedevelopers/inky

⭐ 25 · Rust · GPL-3.0 · 推送 2026-12-11 · [GitHub](https://github.com/robotgamedevelopers/inky) · 组织维护

**面向 Apple M5 的 Inkling 2 Mini 本地推理工具**

inky 是针对 Apple M5 Mac 优化的 Inkling 2 Mini 本地推理程序，通过多条 lane 并行运行以提升吞吐量，README 建议至少 128GB 内存。它不面向交互式使用，定位为接入 nova sprint 等工作系统的批量推理组件。README 提供 sprint bench flash tier 在 MacBook Pro M5 Max 128GB、24 lanes 配置下的基准数据（248.4 cards/hour）。作者团队由 Glenn Fiedler 等多人组成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 针对 Apple M5 Mac 的本地推理优化
- 多 lane 并行运行以提升吞吐量
- 提供 M5 Max 128GB、24 lanes 的基准测试数据
- 定位为 nova sprint 等工作系统的组件

## 适用场景

- 在 Apple M5 Mac 上批量运行 Inkling 2 Mini 推理
- 将本地推理接入 nova sprint 类工作系统

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Fast local inference for **Inkling 2 Mini**, built specifically for **Apple M5 Macs**.
> L9: Not intended for interactive use. Instead, use it as part of a work system like nova sprint.

## 星数曲线

```mermaid
xychart-beta
    title "robotgamedevelopers/inky 星数(近 10 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-06", "2026-12-09", "2026-12-13", "2026-12-20"]
    y-axis "stars" 7 --> 26
    line [8, 10, 13, 14, 19, 20, 21, 24, 25, 25]
```

2026-11-26 8 → 2026-12-20 25（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `aaccb5b8c58a` · [字段定义](../../DATASET.md)*
