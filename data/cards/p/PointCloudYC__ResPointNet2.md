# PointCloudYC/ResPointNet2

⭐ 51 · Python · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/PointCloudYC/ResPointNet2) · 组织维护 · 中文 README

**工业点云语义分割模型 ResPointNet++ 的论文代码与数据集**

论文配套仓库：提出 ResPointNet++，在 PointNet++ 基础上引入局部聚合算子与残差瓶颈模块，采用 U-Net 式编码-解码结构，对工业 LiDAR 点云中的管道与结构构件（管、泵、罐、工字梁、矩形梁）做语义分割。作者自建 8000 万点的专家标注数据集 PSNet5（4 个工业场景约 4000 m²）。仓库提供 conda/uv 安装脚本、自定义 CUDA 算子编译、训练与评测命令及数据集下载（OneDrive/百度云）；预训练模型下载处标注 TOADD。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PSNet5 数据集：8000 万点、5 类工业构件专家标注
- 局部聚合算子与残差瓶颈模块的 PointNet++ 改进结构
- 支持 conda 与 uv 两种安装路径，含自定义 CUDA 算子编译
- 提供分布式训练与评测脚本

## 适用场景

- 对工业厂房 LiDAR 点云做管道与结构构件语义分割
- 复现论文实验并使用 PSNet5 基准数据集
- 基于该网络开展点云分割相关研究

## 场景标签

`目标检测` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L11: Currently, as-built building information modeling (BIM) models from point clouds show great potential in managing b
> L87: PSNet5 dataset contains 80 million data points collected from four different industrial scenes covering nearly 4000

## 星数曲线

```mermaid
xychart-beta
    title "PointCloudYC/ResPointNet2 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-28"]
    y-axis "stars" 50 --> 52
    line [51, 51]
```

2026-12-26 51 → 2026-12-28 51（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `652630cf82e1` · [字段定义](../../DATASET.md)*
