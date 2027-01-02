# lucidrains/SRT-H

⭐ 30 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/lucidrains/SRT-H) · 个人维护

**SRT-H 手术机器人策略模型架构的 PyTorch 实现**

实现 Stanford / Johns Hopkins 提出的 SRT-H 分层手术自主框架的模型架构，通过语言条件模仿学习输出机器人动作。仓库标注为 wip（进行中）。提供 FlowDAgger UI 命令行工具（srt-dagger），可对接任意 Gymnasium 环境做人在环适应；内置五个玩具手术模拟环境（胆囊切除、阑尾切除、疝气等）用于分层策略的端到端测试；支持状态到视觉的 DAgger 蒸馏训练，并包含基于稀疏奖励与 MuJoCo Warp 的双臂缝合、打结训练脚本。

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

- SRT-H 分层模型架构实现，支持 advantage quantile 条件与 test-time QGF
- srt-dagger 命令行工具可接入任意 Gymnasium 环境
- 内置 5 个 mock 手术模拟环境与多视角 CPU 渲染器
- 稀疏奖励下的双臂缝合与打结训练脚本（SGS + x-ppo）

## 适用场景

- 复现或研究 SRT-H 手术机器人模仿学习策略
- 在 Gymnasium 环境中运行 FlowDAgger 人在环策略适应
- 用 mock 手术模拟器做分层策略的端到端测试

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L5: Implementation of the model architecture for SRT-H out of Stanford / Johns Hopkins
> L32: Toy Nim mockup environments (`cholecystectomy`, `appendectomy`, `inguinal_hernia`, `ventral_hernia`, `suturing`) wi
> L79: True bimanual dVRK curved-needle pickup, two-hole wound-lip threading (`5.2 -> 3.6 -> 2.4 mm`), left-forceps distal

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/SRT-H 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 29 --> 31
    line [30, 30]
```

2026-12-04 30 → 2027-01-02 30（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `db1e57fb4cf0` · [字段定义](../../DATASET.md)*
