# Osman-Geomatics93/GCN-Crop-Classification

⭐ 10 · Jupyter Notebook · MIT · 推送 2026-05-03 · [GitHub](https://github.com/Osman-Geomatics93/GCN-Crop-Classification) · 个人维护

**用图卷积网络对 Sentinel-2 卫星影像做 5 类农作物像素级分类**

基于 PyTorch Geometric 的 GCN 农业遥感分类项目：从 Sentinel-2 影像提取 23 个光谱与植被指数特征，构建 KNN（k=8）图后训练 3 层 GCN，将苏丹 Gezira 灌区的农业用地分为棉花、小麦、休耕地、草地、水体 5 类。提供 EDA 脚本、训练脚本、全栅格分块推理（输出 GeoTIFF 分类图）、Jupyter 教程与 Streamlit 交互看板。标注训练数据约 2.4 万像素，测试集报告 5 类召回率均不低于 99.6%；安装需 Python 3.9+，推荐 CUDA GPU，PyTorch 与 PyG 需单独安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 23 特征（10 光谱波段 + 13 植被指数）+ KNN 图 + 3 层 GCN 的分类管线
- 全栅格分块 KNN 图推理，输出与输入同 CRS 的 GeoTIFF 分类图
- Streamlit 四标签页看板：分类图、模型性能、数据探索、架构展示
- 类别不均衡用反频率加权损失处理，带早停（patience=30）

## 适用场景

- 对 Sentinel-2 影像做农作物与地表覆盖分类
- 复现 GCN 在农业遥感场景的训练与评估流程
- 通过 Streamlit 看板无代码查看分类结果与模型指标

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L11: Pixel-level crop classification from **Sentinel-2** satellite imagery using a **Graph Convolutional Network** built
> L40: 3. **GCN training** -- 3-layer GCN with batch normalization, dropout (0.5), and inverse-frequency class weighting
> L178: **Prerequisites:** Python 3.9+, CUDA-capable GPU (recommended)

## 星数曲线

```mermaid
xychart-beta
    title "Osman-Geomatics93/GCN-Crop-Classification 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-10 10 → 2026-12-12 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `b50169427bd2` · [字段定义](../../DATASET.md)*
