# MHKhan50/brats-glioma-segmentation

⭐ 10 · Jupyter Notebook · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/MHKhan50/brats-glioma-segmentation) · 个人维护

**科研用 3D U-Net 与 SwinUNETR 在 BraTS 2023 上的脑胶质瘤分割对比代码库**

面向 BraTS 2023 成人胶质瘤（BraTS-GLI）多参数 MRI 的分割研究工程：在同一协议下对比 MONAI DynUNet 风格的 3D U-Net 与 SwinUNETR，输出按区域（WT/TC/ET）的 Dice、HD95、三种子集成、bootstrap 区间与配对差异分析；含病灶级假阳性尺寸过滤实验、缺序列鲁棒性测试与 modality dropout 再训练。数据经 Synapse 自行获取（需访问权限与 token），训练在 Kaggle GPU notebook 上进行，本地可 pip 安装并运行 pytest。声明为研究软件、非医疗器械。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 患者级 70/10/20 划分、三种子集成与 95% bootstrap 区间的评估协议
- 按 BraTS 惯例输出 WT/TC/ET 三区域 Dice 与 HD95，原图空间评分
- 假阳性 ET 病灶尺寸过滤实验与缺序列、modality dropout 鲁棒性分析
- 提供 Kaggle 三段式 notebook 流水线（预处理/训练/权重发布到 Hugging Face）

## 适用场景

- 复现或对比 BraTS 2023 胶质瘤分割模型结果
- 研究 MRI 序列缺失场景下的分割模型鲁棒性
- 分析病灶级假阳性来源并评估尺寸过滤的取舍

## 场景标签

`科研工具` `目标检测` · 领域:学习与行业

## 证据(README 行号)

> L7: Adult glioma segmentation on multi-parametric MRI from the **BraTS 2023 adult glioma (BraTS-GLI)** training cohort: 
> L9: - **3D U-Net**: MONAI `DynUNet` in the nnU-Net style (residual blocks, instance norm, filters 32 to 320).
> L143: python -m pip install -e ".[train,dev]"

## 星数曲线

```mermaid
xychart-beta
    title "MHKhan50/brats-glioma-segmentation 星数(近 4 点)"
    x-axis ["2026-12-26", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 6 --> 11
    line [7, 9, 10, 10]
```

2026-12-26 7 → 2027-01-01 10（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `50c07ba5f898` · [字段定义](../../DATASET.md)*
