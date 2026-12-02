# OishiLab/OpenMAP-T1

⭐ 50 · Python · NOASSERTION · 推送 2026-11-30 · [GitHub](https://github.com/OishiLab/OpenMAP-T1) · 组织维护 · 中文 README

**深度学习工具：对 3D T1 脑 MRI 做 280 区域全脑分割**

基于卷积神经网络的全脑分区方法，按预处理、裁剪、颅骨剥离、分区、半球分割、合并六阶段处理 T1 加权 MRI，输出覆盖全脑 280 个解剖结构的 JHU-atlas 分区图，另含面向脑沟 CSF 的 OpenMAP-T1c 变体。面向神经科学与临床研究者，命令行运行，支持 CPU 与 GPU，提供 uv/pip/Docker 安装与 HuggingFace 在线应用、Colab 入口；预训练模型需另行申请下载，单例处理耗时在 50-90 秒量级。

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

- 六阶段 CNN 流水线将 T1 MRI 分区为 280 个解剖区域
- 提供 OpenMAP-T1 与 OpenMAP-T1c 两个模型变体，可 --mode auto 自动识别
- uv / pip / Docker 三种安装路径，支持 CPU 与 GPU 推理
- 输出 NIfTI，可选 native/conform/both 体素网格与 .nii/.nii.gz 后缀

## 适用场景

- 对科研或临床 T1 脑 MRI 批量做全脑 280 区域分区
- 在无法运行多小时传统方法的临床图像上做快速分区
- 通过 HuggingFace Space 或 Colab 在云端试跑分割

## 场景标签

`科研工具` `目标检测` · 领域:学习与行业

## 证据(README 行号)

> L21: **OpenMAP-T1: A Rapid Deep-Learning Approach to Parcellate 280 Anatomical Regions to Cover the Whole Brain**
> L28: **Abstract**: *This study introduces OpenMAP-T1, a deep learning-based method for rapid and accurate whole brain pa
> L167: Using OpenMAP-T1 is straightforward. You can use it in a terminal on Linux, macOS, or Windows. We provide CPU as w

## 星数曲线

```mermaid
xychart-beta
    title "OishiLab/OpenMAP-T1 星数(近 4 点)"
    x-axis ["2026-10-30", "2026-11-06", "2026-11-08", "2026-12-02"]
    y-axis "stars" 48 --> 51
    line [50, 49, 50, 50]
```

2026-10-30 50 → 2026-12-02 50（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `05a7bc07f470` · [字段定义](../../DATASET.md)*
