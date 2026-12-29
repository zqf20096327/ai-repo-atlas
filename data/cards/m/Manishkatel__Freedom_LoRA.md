# Manishkatel/Freedom_LoRA

⭐ 13 · Python · 推送 2026-12-23 · [GitHub](https://github.com/Manishkatel/Freedom_LoRA) · 个人维护

**让 SDXL 正确画出施工 PPE 装备的 92.7M 参数 LoRA**

一个面向 Stable Diffusion XL 的 LoRA 适配器，通过触发词让生成图像正确呈现焊接面罩、全面罩呼吸器、耳罩和全身安全带，人物、姿态、场景与镜头仍由普通 prompt 控制。仓库公开其 PPE-v4 数据集构建流程（Z-Image Turbo 生成 160 张、人工检修）、ostris/ai-toolkit 训练配置（RTX 4090、3000 步）、ComfyUI 工作流文件，以及用 VQAScore/MANIQA/MUSIQ 对 SDXL、FLUX.2 Klein、Qwen-Image-Edit 的对比评测。LoRA 权重因 GitHub 100 MB 限制未随仓库分发。面向需要施工安全装备训练数据与生成能力的开发者与研究者。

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

- 92.7M 可训练参数（SDXL 的 2.6%），文件 177.1 MB，评测 PPE 正确率 84.5%
- 附 PPE-v4 数据集管线：160 张合成图、触发词标注与生成元数据清单
- 提供 ComfyUI API 格式工作流与 ai-toolkit 训练配置 yaml
- 对 SDXL base/FLUX.2 Klein 4B/Qwen-Image-Edit 20B 的四模型同 prompt 对比评测

## 适用场景

- 生成含正确施工安全装备的合成训练图像
- 为缺失 PPE 类别的检测数据集补充素材
- 在 ComfyUI 中加载 LoRA 生成可控制人物与场景的图像
- 复现 LoRA 训练与评测流程

## 场景标签

`图像生成` `微调` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: An SDXL LoRA that teaches Stable Diffusion XL to draw four kinds of construction safety gear the right way:
> L90: Trained with ostris/ai-toolkit on one RTX 4090 (24 GB). Config:
> L117: ### 4. Generate in ComfyUI

## 星数曲线

```mermaid
xychart-beta
    title "Manishkatel/Freedom_LoRA 星数(近 6 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-23", "2026-12-26", "2026-12-29"]
    y-axis "stars" 4 --> 14
    line [5, 6, 11, 12, 13, 13]
```

2026-12-16 5 → 2026-12-29 13（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `7a264441fcce` · [字段定义](../../DATASET.md)*
