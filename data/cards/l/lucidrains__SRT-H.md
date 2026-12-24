# lucidrains/SRT-H

⭐ 30 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/lucidrains/SRT-H) · 个人维护

**SRT-H 手术机器人模仿学习模型架构实现**

Stanford / Johns Hopkins 提出的 SRT-H 分层手术自主框架的模型架构实现（wip）。提供 FlowDAgger UI 命令行入口，可在任意 Gymnasium 环境运行；内置五个模拟手术的玩具 Nim 环境（胆囊切除、阑尾切除、疝气、缝合等）用于端到端策略测试；支持 state-to-vision DAgger 蒸馏与稀疏奖励下的双臂缝合训练（SGS + x-ppo + MuJoCo Warp 物理）。附 9 篇相关论文的 BibTeX 引用。README 未给出安装步骤。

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

- 实现 SRT-H 分层模仿学习模型架构
- srt-dagger 命令行支持任意 Gymnasium 环境
- 五个模拟手术玩具环境与多视图 CPU 渲染器
- 稀疏奖励双臂缝合训练（SGS、x-ppo、MuJoCo Warp）

## 适用场景

- 复现或研究 SRT-H 手术机器人策略架构
- 在模拟手术环境中做模仿学习/DAgger 蒸馏实验
- 测试稀疏奖励下的双臂操作技能训练

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L5: Implementation of the model architecture for SRT-H out of Stanford / Johns Hopkins
> L25: Toy Nim mockup environments (`cholecystectomy`, `appendectomy`, `inguinal_hernia`, `ventral_hernia`, `suturing`) wi

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/SRT-H 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 29 --> 31
    line [30, 30]
```

2026-11-25 30 → 2026-12-24 30（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `c1f67c5b35b2` · [字段定义](../../DATASET.md)*
