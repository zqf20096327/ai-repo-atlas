# codewith-rafi/FROST

⭐ 3 · Python · NOASSERTION · 推送 2026-11-11 · [GitHub](https://github.com/codewith-rafi/FROST) · 个人维护

**用粒计算结构掩码引导一步扩散图像翻译的科研代码库**

FROST 在训练期为每张图预计算结构置信掩码（粒球 + 模糊粗糙上下近似），以 λ=0.10 的结构保持损失加入 CycleGAN-Turbo 目标函数，比较 binary/fuzzy/fuzzy-rough 三种掩码与基线。掩码仅用于训练，推理仍为原一步前向传播。在 Horse↔Zebra 与 BDD100K Day↔Night 子集上以 Clean-FID 和 DINO-Struct 评估 16 组条目，附配对 bootstrap 显著性检验与定性对比网格。需自备数据集与 CUDA GPU，Linux 下通过 bash 启动脚本运行训练、评估、单图推理与 pytest 测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 训练期掩码加权结构损失，推理无额外开销
- 三种粒计算掩码家族在统一协议下对比
- Clean-FID 与 DINO-Struct 全量留出集评估，含 bootstrap 区间
- 提供预计算掩码、训练、评估、单图推理脚本与测试套件

## 适用场景

- 复现非配对图像翻译（马↔斑马、昼夜转换）实验
- 研究粒计算/模糊粗糙集信号对扩散训练的影响
- 在自己的数据集上预计算结构掩码并微调 SD-Turbo

## 场景标签

`图像生成` `科研工具` `微调` · 领域:内容生成

## 证据(README 行号)

> L3: **Granular-computing structure masks that guide one-step diffusion image translation during training.**
> L27: FROST builds a **structure-confidence mask** for every training image using **granular balls**: clusters of image p
> L84: 1. **Offline mask precomputation (CPU, once per dataset).** Every training image is turned into a structure-confide

## 星数曲线

```mermaid
xychart-beta
    title "codewith-rafi/FROST 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-14"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-13 3 → 2026-12-14 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `e7da569d251d` · [字段定义](../../DATASET.md)*
