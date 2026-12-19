# lucidrains/SRT-H

⭐ 30 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/lucidrains/SRT-H) · 个人维护

**SRT-H 自主手术分层模型架构的实现库**

Stanford/Johns Hopkins 提出的 SRT-H（基于语言条件模仿学习的自主手术分层框架）模型架构实现。提供 FlowDAgger UI 命令行工具，可在任意 Gymnasium 环境中运行，并附带五个玩具手术模拟器环境（胆囊切除、阑尾切除、疝气等），内置 CPU 多视角渲染器用于分层策略的端到端测试；支持状态到视觉的 DAgger 蒸馏运行。仓库标注为进行中（wip），以引用文献形式给出相关论文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- SRT-H 分层手术策略模型架构实现
- srt-dagger 命令行工具，兼容任意 Gymnasium 环境
- 五个玩具手术模拟环境与 CPU 多视角渲染器
- 支持状态到视觉的 DAgger 蒸馏（--distill_from_state）

## 适用场景

- 复现 SRT-H 论文的分层模仿学习策略
- 在模拟手术环境中做策略蒸馏与端到端测试
- 基于 Gymnasium 环境运行 FlowDAgger 人类在环训练

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L5: Implementation of the model architecture for SRT-H out of Stanford / Johns Hopkins
> L25: Toy Nim mockup environments (`cholecystectomy`, `appendectomy`, `inguinal_hernia`, `ventral_hernia`, `suturing`) wi
> L59:     title   = {SRT-H: A Hierarchical Framework for Autonomous Surgery via Language Conditioned Imitation Learning},

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/SRT-H 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 29 --> 31
    line [30, 30]
```

2026-11-20 30 → 2026-12-19 30（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `afd14999919f` · [字段定义](../../DATASET.md)*
