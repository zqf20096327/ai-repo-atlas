# lucidrains/robo_ttt

⭐ 142 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/lucidrains/robo_ttt) · 个人维护

**机器人策略 RoboTTT 方法的 PyTorch 实现库**

对 Stanford 与 Nvidia 研究者提出的 RoboTTT（机器人策略上下文扩展方法）的 PyTorch 实现，以 pip 包形式提供。核心接口包括 TTTWrapper 与 MemoryKeyValueBind（2 层 MLP 记忆）、可替换的 fwPKMWrapper（Fast Weight Product Key Memory），以及可将 MimicVideo、π₀ 等策略模型包裹进 RoboTTT 的完整策略包装器；支持潜空间前向动力学建模（predict_next_latent），通过 next-state 表示预测监督动作生成，无需原始像素重建。README 附五篇被引论文的 BibTeX。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- TTTWrapper 与 MemoryKeyValueBind 提供 2 层 MLP 记忆的独立用法
- fwPKMWrapper 可直接替换为 Fast Weight Product Key Memory
- 可将 MimicVideo、pi-zero-pytorch 等策略模型包裹为 RoboTTT
- 支持潜空间前向动力学与可定制的动力学损失加权

## 适用场景

- 在机器人策略中集成 test-time training 记忆模块
- 为 MimicVideo 或 π₀ 策略加上下文扩展能力
- 复现或研究 RoboTTT 相关论文方法

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L5: Implementation of RoboTTT proposed by Yunfan Jiang et al. of Stanford and Nvidia.
> L17: Using `MemoryKeyValueBind` and `TTTWrapper` standalone with a 2-layer MLP memory:
> L37: Wrapping a policy model (e.g. `MimicVideo`) with `RoboTTT`:

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/robo_ttt 星数(近 12 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-13", "2026-12-20", "2026-12-21"]
    y-axis "stars" 126 --> 143
    line [127, 128, 129, 131, 132, 133, 134, 137, 140, 141, 142, 142]
```

2026-11-22 127 → 2026-12-21 142（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `1ecdf9bbfe7e` · [字段定义](../../DATASET.md)*
