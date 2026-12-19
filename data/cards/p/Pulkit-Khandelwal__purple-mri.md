# Pulkit-Khandelwal/purple-mri

⭐ 26 · Python · 推送 2026-12-09 · [GitHub](https://github.com/Pulkit-Khandelwal/purple-mri) · [官网](https://purple-mri.readthedocs.io) · 组织维护

**死后人脑高分辨 MRI 的分割、皮层重建与分区分析工具包**

面向高分辨率死后人脑 MRI 的开源处理工具包，提供 DL 分割、组织清理与合并、皮层表面重建、图谱投射与七种图谱合并及群体分析。提供三种运行路径：ITK-SNAP 远程分布式分割服务、Python CLI + Docker、直接 Docker/Singularity；容器镜像内置训练模型、FreeSurfer、Convert3D 与图谱资源。推理需 Linux Docker 主机与 NVIDIA GPU，表面与图谱处理需 FreeSurfer 许可证；按被试、对比度与半球分批处理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- DL 分割保留 MTL 与皮层下结构（WM 107、皮层 GM 101）
- 输出 DKT、Destrieux、Glasser、Schaefer400、Economo、Julich、Brainnetome 七种图谱合并
- 支持 --resume 断点续跑、--dry-run 与容器输入/模型预检
- 提供 Singularity SIF 镜像与 ITK-SNAP 远程分割服务（无需本地 Docker/GPU）

## 适用场景

- 对 7T 死后人脑 MRI 做分割与皮层分区
- 神经退行性疾病研究中做结构与病理关联的定量分析
- 构建群体模板并进行基于表面或体素的群体分析
- 婴幼儿脑 MRI 的皮层重建与 M-CRIB-S 映射

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L4: Open source toolkit for surface reconstruction, segmentation, parcellation, registration and group-wise analysis for
> L41: The full command performs DL segmentation, tissue cleanup and merging, cortical

## 星数曲线

```mermaid
xychart-beta
    title "Pulkit-Khandelwal/purple-mri 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-11-20 26 → 2026-12-19 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `68ba6d70863c` · [字段定义](../../DATASET.md)*
