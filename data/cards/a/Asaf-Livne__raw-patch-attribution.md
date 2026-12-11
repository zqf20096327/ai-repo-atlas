# Asaf-Livne/raw-patch-attribution

⭐ 36 · Python · MIT · 推送 2026-11-17 · [GitHub](https://github.com/Asaf-Livne/raw-patch-attribution) · [官网](https://asaf-livne.github.io/RPA/) · 组织维护

**研究者用的图像来源模型归因工具：从像素判断生成模型**

RPA（Raw-Patch Attribution）提供一个约 6M 参数的 CNN，将输入图像切分为 64×64 patch 逐一分类后加权聚合，输出该图像由哪个文生图模型生成的归因标签；仅依赖原始像素，不读取生成器权重、VAE 或 prompt。提供 DRAGON（25 类）与 OpenFake（27 类）预训练 checkpoint、train/eval/adapt 脚本，并支持开集拒绝、无监督谱系聚类与少量样本适配新模型。面向研究与取证场景，Python/PyTorch 实现，MIT 许可发布。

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

- ~6M 参数 CNN，仅凭原始像素做黑盒模型归因
- 分辨率 64² 至 4096² 无需重训练，推理成本与候选模型数无关
- 同一 backbone 支持开集拒绝、无监督谱系发现与 few-shot 适配
- 发布 DRAGON/OpenFake 两个预训练 checkpoint（各约 25 MB）

## 适用场景

- 判断一张图像出自哪个文生图模型
- 对未见过的生成器做开集拒绝与来源聚类
- 冻结 backbone 后用少量标注图像适配新模型

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L14: *Attribute an image to the model that generated it — from raw pixels, with a ~6M-parameter CNN.*
> L35: **RPA** (Raw-Patch Attribution) attributes images in the strictest black-box
> L60: |**02**|**Per-patch classification**|A compact ~6M-parameter CNN — three strided-conv blocks, global average pool, 

## 星数曲线

```mermaid
xychart-beta
    title "Asaf-Livne/raw-patch-attribution 星数(近 4 点)"
    x-axis ["2026-11-12", "2026-11-15", "2026-11-20", "2026-12-11"]
    y-axis "stars" 34 --> 37
    line [36, 35, 36, 36]
```

2026-11-12 36 → 2026-12-11 36（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `a0d7eacdaac8` · [字段定义](../../DATASET.md)*
