# loyiv/ITP

⭐ 19 · Python · MIT · 推送 2026-10-29 · [GitHub](https://github.com/loyiv/ITP) · [官网](https://arxiv.org/abs/2601.08955) · 组织维护

**ITP：LLM agent 借世界模型自适应前瞻减少长程任务错误**

EMNLP 论文 Imagine-then-Plan 的官方代码实现。ITP 用学习到的文本世界模型做自适应 K 步想象推演，再结合当前状态与预测轨迹选择动作，将决策过程形式化为 POIMDP。提供两种实例：免训练的推理时增强 ITP-I（自适应视野选择→世界模型想象→反思后行动）与强化学习训练的 ITP-R（K-head 预测器，伪标签、SFT 预热、在线 A2C 三阶段训练）。含世界模型训练、ALFWorld/ScienceWorld 评测脚本，依赖 conda/Python 3.9+ 与 CUDA 设备。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 学习型文本世界模型的自适应 K 步想象推演
- ITP-I 推理时增强，无需参数更新
- ITP-R 三阶段训练：伪标签、SFT 预热、在线 A2C
- 附 ALFWorld 与 ScienceWorld 评测脚本

## 适用场景

- 复现论文中 ALFWorld/ScienceWorld 上的 agent 实验
- 在自己的长程任务中接入世界模型前瞻推理
- 研究 K 步前瞻深度的自适应学习机制

## 场景标签

`模型评测` `强化学习` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9: Currently, LLM agents often make irreversible mistakes in long-horizon tasks because they cannot reliably look ahead
> L31: ITP-I enhances an LLM agent *at inference time* without parameter updates. The agent follows a three-stage **Imagin
> L183: python -u -m foresight_eval \

## 星数曲线

```mermaid
xychart-beta
    title "loyiv/ITP 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-04", "2026-12-22"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-11-23 18 → 2026-12-22 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `506632aaa903` · [字段定义](../../DATASET.md)*
