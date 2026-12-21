# lucidrains/attention-contact-planning

⭐ 26 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/lucidrains/attention-contact-planning) · 个人维护

**ETH 人形机器人注意力接触规划论文的 PyTorch 实现**

复现论文 Humanoid Mobility via Attention-based Contacts 的模型实现：提供交叉注意力模块（本体 query 对地形点做注意力，index 0 为可学习的 no-contact slot）、基于注意力 logits 的接触分布损失，以及解耦的 TerrainContactPlanner 在 MuJoCo 跑步石四足场景下对基线跟踪器的验证脚本。通过 pip 安装，标注为 wip，引用中包含 Talking-Heads Attention 与 Perceiver。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- CrossAttention 模块：body query 对地形点做注意力，含可学习 no-contact slot
- contact_probs_loss 支持从注意力 logits 直接对软目标训练
- TerrainContactPlanner 在 MuJoCo stepping-stones 四足任务上的验证脚本

## 适用场景

- 复现或研究基于注意力的人形机器人接触规划方法
- 将交叉注意力地形接触模块接入自己的机器人学习管线

## 场景标签

 · 领域:机器人/深度学习研究

## 证据(README 行号)

> L3: Implementation of Humanoid Mobility via Attention-based Contacts (paper), out of ETH Zürich
> L13: The proposed cross attention, where body queries attend over terrain points, with a learned no-contact slot at inde

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/attention-contact-planning 星数(近 9 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-10", "2026-12-16", "2026-12-19", "2026-12-21"]
    y-axis "stars" 20 --> 27
    line [21, 22, 23, 24, 25, 26, 25, 26, 26]
```

2026-11-22 21 → 2026-12-21 26（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f1949e8e690c` · [字段定义](../../DATASET.md)*
