# Pulkit-Khandelwal/purple-mri

⭐ 26 · Python · 推送 2026-12-20 · [GitHub](https://github.com/Pulkit-Khandelwal/purple-mri) · [官网](https://purple-mri.readthedocs.io) · 组织维护

**离体人脑 MRI 分割、皮层重建与分区分析工具包**

面向高分辨率死后人脑 MRI 的开源处理工具包，提供深度学习分割、组织清理合并、皮层重建、图谱投影与七种图谱合并及群体分析。提供三种运行路径：ITK-SNAP 远程分布式分割服务（无需本地 Docker 或 GPU）、Python CLI 调 Docker 容器、直接 Docker/Singularity。容器内置训练模型、FreeSurfer、Convert3D 与图谱资源；深度学习推理需 NVIDIA GPU 与 FreeSurfer 许可证。以 PyPI 包发布 Python 启动器，支持 --resume、--dry-run 与分阶段运行。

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

- DL 分割、皮层重建、图谱投影与 DKT/Destrieux/Glasser 等 7 种最终图谱合并
- 三种运行路径：ITK-SNAP 远程服务、Python CLI + Docker、Singularity/Apptainer
- 可选输出：概率图、分割彩色 MP4 视频、皮层深度（体素/表面两种）
- 支持 --resume 断点续跑与 --preflight-only 输入/模型预检

## 适用场景

- 对 7T 离体脑 MRI 做分割与皮层分区以研究神经退行性病变
- 通过 ITK-SNAP 远程服务在无本地 GPU 的机器上完成分割
- 构建人群模板并做基于表面或体素的群体分析
- 婴儿脑重建与 M-CRIB-S 映射工作流

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L4: Open source toolkit for surface reconstruction, segmentation, parcellation, registration and group-wise analysis for
> L21: |Python CLI with Docker|Python 3.9+, Docker, and GPU access for DL|Installation and quick start|
> L27: The Python package supplies the launcher. Use a Linux Docker host with NVIDIA GPU

## 星数曲线

```mermaid
xychart-beta
    title "Pulkit-Khandelwal/purple-mri 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-11-25 26 → 2026-12-24 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `7744e179eb14` · [字段定义](../../DATASET.md)*
