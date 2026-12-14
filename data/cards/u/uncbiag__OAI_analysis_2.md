# uncbiag/OAI_analysis_2

⭐ 33 · Jupyter Notebook · NOASSERTION · 推送 2026-12-08 · [GitHub](https://github.com/uncbiag/OAI_analysis_2) · 组织维护

**面向骨关节炎研究者的膝关节 MRI 软骨分割与厚度分析工具**

针对骨关节炎倡议（OAI）MRI 数据的开源分析流水线：以 3D U-Net 做股骨/胫骨软骨分割，用 uniGradICON 配准到膝关节图谱空间，构建软骨网格并做最近点厚度测量，展开为 2D 厚度图谱。以 PyPI 包发布，提供 CLI 与 Python API（OAPipeline），各阶段可通过 YAML 配置替换或以插件扩展；支持项目管理、断点续跑、GPU/CPU 并行、输出质量检查与溯源记录。需 Python 3.11+；GPU 处理需先安装 CUDA 版 PyTorch。首次使用时下载网络权重与测试数据到本地缓存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 3D U-Net 自动软骨分割与深度配准（uniGradICON）到膝图谱空间
- 软骨厚度测量与 2D 厚度图谱展开（柱面坐标/平面投影）
- 各阶段可通过 YAML 配置替换，支持 entry-point 插件扩展
- 项目管理：断点续跑、多 GPU/CPU 并行、质检标记与 provenance 记录

## 适用场景

- 批量处理 OAI 膝关节 MRI 并提取软骨厚度生物标志物
- 将 DICOM 序列一键跑完分割、配准、厚度测量的完整流程
- 在集群（SLURM）上并行分析大量病例并跟踪失败重试

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L30: 1. **Deep Learning Segmentation**: Automatic cartilage segmentation (femoral and tibial cartilage) using a 3D UNet.
> L22: This repository contains open-source analysis approaches for the Osteoarthritis Initiative (OAI) magnetic resonance
> L82: Python 3.11 or newer is required. For GPU processing, install the CUDA build of PyTorch first,

## 星数曲线

```mermaid
xychart-beta
    title "uncbiag/OAI_analysis_2 星数(近 4 点)"
    x-axis ["2026-11-15", "2026-12-03", "2026-12-12", "2026-12-14"]
    y-axis "stars" 30 --> 34
    line [31, 32, 33, 33]
```

2026-11-15 31 → 2026-12-14 33（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `2aae7635d9bc` · [字段定义](../../DATASET.md)*
