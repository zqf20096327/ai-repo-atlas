# Alpha9584/mimir-visual-decoder

⭐ 9 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/Alpha9584/mimir-visual-decoder) · 个人维护

**消费级 GPU 上从 7T fMRI 重建所见图像的脑解码模型**

作者在 Natural Scenes Dataset（NSD）上从零构建的 fMRI 脑到图像检索解码器：每名被试一个线性适配器加跨 8 名被试共享的 2 层头（每被试约 27-30M 激活参数），以冻结 DreamSim-SynCLR 的 4x4 patch token 为目标空间，用 BiMixCo 对比损失训练，单次训练约 3.6 分钟。README 给出 300-way/1000-way 检索指标、逐被试结果、21 项消融实验记录与限制说明。面向神经科学与脑解码研究者，单张 RTX 5070 12GB 即可复现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单张 RTX 5070 12GB 训练约 3.6 分钟/次，10 次集成 300-way 检索 99.20%/99.37%
- DreamSim-SynCLR 4x4 patch token 作为目标空间，12,288 维
- BiMixCo 对比训练 + 基于检索准确率的早停
- 21 项验证集消融记录（配对 bootstrap 95% CI）

## 适用场景

- 在消费级 GPU 上复现 fMRI 脑到图像检索实验
- 研究人觉对齐视觉模型与 patch token 分辨率对脑解码的影响
- 参考 NSD 数据集上的被试内/跨被试训练流程

## 场景标签

`科研工具` `多模态` · 领域:学习与行业

## 证据(README 行号)

> L5: Everything here was built from scratch on the Natural Scenes Dataset (NSD). I started with a blank notebook, hand-de
> L18: |**This model, 1 run** *(mean of 10, +/-0.10 / +/-0.07)*|**98.49%**|**98.71%**|**~27-30M**|**1x RTX 5070 12 GB, ~3.

## 星数曲线

```mermaid
xychart-beta
    title "Alpha9584/mimir-visual-decoder 星数(近 4 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-12"]
    y-axis "stars" 5 --> 10
    line [6, 8, 9, 9]
```

2026-12-06 6 → 2026-12-12 9（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `7c7d0a9c195e` · [字段定义](../../DATASET.md)*
