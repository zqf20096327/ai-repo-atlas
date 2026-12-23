# ratschlab/aestetik

⭐ 29 · Jupyter Notebook · MIT · 推送 2026-11-30 · [GitHub](https://github.com/ratschlab/aestetik) · [官网](https://academic.oup.com/bioinformatics/advance-article/doi/10.1093/bioinformatics/btag316/8692433) · 组织维护

**为生物医学研究者从空间转录组与形态学数据学习点级表征**

AESTETIK 是一个卷积自编码器模型，在点（spot）水平联合整合空间转录组与形态学信息，在邻域水平整合拓扑信息，学习用于下游任务的点级表征；预处理、PCA 降维、聚类标签与多三元组损失构成其训练流程，输出可用于聚类与形态学分析。以 Python 包发布，遵循 scikit-learn 的 fit/transform/predict 接口，支持 H&E 图像与空间转录组的多模态及基于 Harmony、scVI 的跨样本整合。形态学点提取辅助功能需另行安装 pyvips。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 卷积自编码器联合建模空间转录组、形态学与拓扑信息
- 遵循 scikit-learn fit/transform/predict 估计器接口
- 支持多模态（H&E 图像 + 空间转录组）与 Harmony/scVI 跨样本整合
- 提供示例与模拟数据 notebook

## 适用场景

- 对空间转录组数据做多模态表征学习与聚类
- 结合 H&E 形态学图像分析肿瘤组织的空间生物学结构
- 跨样本整合多张切片的空间转录组数据

## 场景标签

 · 领域:生命科学/计算病理学

## 证据(README 行号)

> L27: We introduce AESTETIK, a convolutional autoencoder model. It jointly integrates transcriptomics and morphology info
> L72: aestetik.__version__`. AESTETIK follows the scikit-learn ``fit`` /

## 星数曲线

```mermaid
xychart-beta
    title "ratschlab/aestetik 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-16", "2026-12-23"]
    y-axis "stars" 27 --> 30
    line [28, 29, 29]
```

2026-11-24 28 → 2026-12-23 29（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d528a3933de9` · [字段定义](../../DATASET.md)*
