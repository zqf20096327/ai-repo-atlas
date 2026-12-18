# OishiLab/OpenMAP-T1

⭐ 50 · Python · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/OishiLab/OpenMAP-T1) · 组织维护

**对 T1 脑 MRI 做全脑分割与 280 区域分区的研究工具**

基于多个卷积神经网络、分六个阶段（预处理、裁剪、颅骨剥离、分区、半球分割、合并）将 T1 加权脑 MRI 分区为覆盖全脑的 280 个解剖结构的深度学习管线，另含针对脑沟周围 CSF 的 OpenMAP-T1c 变体，可自动检测运行模式。提供 uv/pip/Docker 三种安装途径及 HuggingFace 在线应用，支持 CPU 与 GPU（CUDA AMP）。每例约 50 秒（GPU），预训练模型需另行申请下载。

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

- 六个阶段的深度学习管线，输出 280 个解剖区域的分区图
- 自动检测 T1/T1c 两种权重模式（--mode auto）
- 支持 uv、pip、Docker 三种安装方式与 CPU/GPU 运行
- 输出支持 native/conform 1mm 两种体素网格及 NIfTI 格式选择

## 适用场景

- 对 T1 加权脑 MRI 批量做全脑 280 区域分区
- 处理临床来源、扫描条件多样的 MRI 数据
- 在 Colab 或本地服务器上运行脑分割管线

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L29: **Abstract**: *This study introduces OpenMAP-T1, a deep learning-based method for rapid and accurate whole brain pa
> L36: OpenMAP is a family of deep-learning models that parcellate the whole brain into 280 anatomical regions.
> L168: Using OpenMAP-T1 is straightforward. You can use it in a terminal on Linux, macOS, or Windows. We provide CPU as w

## 星数曲线

```mermaid
xychart-beta
    title "OishiLab/OpenMAP-T1 星数(近 2 点)"
    x-axis ["2026-11-19", "2026-12-18"]
    y-axis "stars" 49 --> 51
    line [50, 50]
```

2026-11-19 50 → 2026-12-18 50（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `022917c4ba82` · [字段定义](../../DATASET.md)*
