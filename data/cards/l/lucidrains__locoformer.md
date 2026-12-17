# lucidrains/locoformer

⭐ 133 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/lucidrains/locoformer) · 个人维护

**机器人跨本体运动控制研究库：Transformer-XL 上下文自适应**

复现 LocoFormer 论文的 PyTorch 实现：在仿真中用 Transformer-XL 对多种机器人本体进行跨 embodiment 训练，配合极端域随机化，XL 记忆跨多次试验延续，使机器人在迁移到真实环境时获得上下文内自适应能力。README 提供 pip 安装、Python 用法示例，以及 Microduck 双足机器人 sim-to-real 步态的 PPO 训练脚本（支持周期性评估视频渲染与最佳检查点恢复训练）。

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

- 跨本体（cross-embodiment）Transformer-XL 训练与上下文内自适应
- Microduck 双足 sim-to-real 步态训练脚本（PPO）
- 支持渲染周期性评估视频与从最佳检查点恢复训练

## 适用场景

- 训练双足机器人的自适应行走步态
- 研究跨机器人本体的通用运动控制策略
- 复现论文中的域随机化 sim-to-real 实验设置

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L7: The gist is they trained a simple Transformer-XL in simulation on robots with many different bodies (cross-embodimen
> L26: You can train an adaptive bipedal walking gait for the Microduck biped robot from scratch using `Locoformer` and PP

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/locoformer 星数(近 5 点)"
    x-axis ["2026-11-18", "2026-12-03", "2026-12-12", "2026-12-16", "2026-12-17"]
    y-axis "stars" 129 --> 134
    line [130, 131, 132, 133, 133]
```

2026-11-18 130 → 2026-12-17 133（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `a1fdb46b6d88` · [字段定义](../../DATASET.md)*
