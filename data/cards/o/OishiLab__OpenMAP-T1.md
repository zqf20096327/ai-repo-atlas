# OishiLab/OpenMAP-T1

⭐ 51 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/OishiLab/OpenMAP-T1) · 组织维护

**神经影像研究者：用深度学习对 3D T1 脑 MRI 做全脑 280 区分割**

一个基于 CNN 的脑 MRI 分割工具，将 T1 加权全脑 MRI 分为预处理、裁剪、颅骨剥离、分区、半球分割与合并六个阶段，输出覆盖全脑的 280 个解剖结构标注（基于 JHU-atlas），含灰质与白质细节结构。另含 OpenMAP-T1c 变体，针对皮层沟槽脑脊液等区域，目前处于同行评审阶段、权重可能变化。提供 uv、pip 与 Docker 三种安装方式，支持 CPU 与 GPU 运行，GPU 上单例约 50 秒。需申请下载预训练模型放置于 MODEL_FOLDER。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六个阶段的 CNN 流水线，输出 280 个解剖区域的 NIfTI 分割图
- 支持 --mode auto/t1/t1c、--output-space native/conform/both 等输出选项
- 提供 uv、pip、Docker 三种安装方式，支持 Linux/macOS/Windows
- 配套 Hugging Face 在线应用与 Colab 入口

## 适用场景

- 对 T1 加权脑 MRI 做全脑 280 区域自动分区
- 处理临床场景下磁场强度、扫描条件各异的 MRI 数据
- 以 1mm 网格输出 conform 或 native 空间的分割结果

## 场景标签

 · 领域:生命科学/神经影像

## 证据(README 行号)

> L22: **OpenMAP-T1: A Rapid Deep-Learning Approach to Parcellate 280 Anatomical Regions to Cover the Whole Brain**
> L29: **Abstract**: *This study introduces OpenMAP-T1, a deep learning-based method for rapid and accurate whole brain pa
> L36: OpenMAP is a family of deep-learning models that parcellate the whole brain into 280 anatomical regions.

## 星数曲线

```mermaid
xychart-beta
    title "OishiLab/OpenMAP-T1 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-24", "2026-12-26"]
    y-axis "stars" 49 --> 52
    line [50, 51, 51]
```

2026-11-27 50 → 2026-12-26 51（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `eca2d258b30d` · [字段定义](../../DATASET.md)*
