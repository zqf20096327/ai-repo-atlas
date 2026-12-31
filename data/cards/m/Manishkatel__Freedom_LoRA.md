# Manishkatel/Freedom_LoRA

⭐ 13 · Python · 推送 2026-12-29 · [GitHub](https://github.com/Manishkatel/Freedom_LoRA) · [官网](https://freedomlora-docs.vercel.app) · 个人维护

**研究者发布的 92.7M 参数 SDXL LoRA：生成佩戴正确施工 PPE 的图像**

面向建筑安全领域研究者与从业者的 LoRA 模型仓库：训练 SDXL LoRA 使扩散模型能正确画出焊接面罩、全面罩呼吸器、耳罩与全身安全带四种 PPE，同时把人物、姿态、动作、场景与相机留给提示词自由控制。动机是公开 PPE 数据集中这几类装备稀缺。仓库附带 PPE-v4 数据集构建管线（160 张图、16 字段审校记录）、ai-toolkit 训练配置、ComfyUI 工作流 JSON 与评估流程（VQAScore/MANIQA/MUSIQ）。LoRA 权重因 GitHub 100 MB 文件限制未随仓库提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四个迭代 LoRA 及训练记录，最终版 PPE 正确率 84.5%（32 条测试提示）
- PPE-v4 数据集 160 张图含逐图 16 字段审校与生成器/种子清单
- 提供 ai-toolkit 训练配置与 ComfyUI 工作流复现管线
- 与 SDXL base、FLUX.2 Klein 4B、Qwen-Image-Edit 20B 的同提示对比评估

## 适用场景

- 为缺少安全带/呼吸器/耳罩/焊接面罩样本的 PPE 检测器合成训练数据
- 在 ComfyUI 中用触发词生成佩戴指定安全装备的工地场景图
- 作为研究参考复现 LoRA 数据集构建、训练与评估流程

## 场景标签

`图像生成` `微调` · 领域:内容生成

## 证据(README 行号)

> L3: An SDXL LoRA that teaches Stable Diffusion XL to draw four kinds of construction safety gear the right way:
> L129: Trained with ostris/ai-toolkit on one RTX 4090 (24 GB). Config:

## 星数曲线

```mermaid
xychart-beta
    title "Manishkatel/Freedom_LoRA 星数(近 6 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-23", "2026-12-26", "2026-12-31"]
    y-axis "stars" 4 --> 14
    line [5, 6, 11, 12, 13, 13]
```

2026-12-16 5 → 2026-12-31 13（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `ebc69c669984` · [字段定义](../../DATASET.md)*
