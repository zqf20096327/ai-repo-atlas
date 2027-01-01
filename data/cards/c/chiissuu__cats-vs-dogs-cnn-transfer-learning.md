# chiissuu/cats-vs-dogs-cnn-transfer-learning

⭐ 3 · Jupyter Notebook · MIT · 推送 2026-12-11 · [GitHub](https://github.com/chiissuu/cats-vs-dogs-cnn-transfer-learning) · [官网](https://www.kaggle.com/competitions/u-tad-26-ai-cat-or-dog) · 个人维护

**猫狗图像分类教学项目：CNN 与 VGG16 迁移学习四组实验对比**

一门人工智能课程作业（2026-2027 学年）并提交 Kaggle 竞赛的项目：用 Keras/TensorFlow 实现猫狗图像分类，包含从零训练 CNN 到 ImageNet 预训练 VGG16 冻结微调的四个实验（E0–E3），含数据加载、EDA、训练曲线与模型对比，选定模型在验证集 accuracy 98.72%、Kaggle Public Score 91.0%。以单个 Jupyter Notebook 交付，数据来自 Kaggle 竞赛且不在仓库内，可在 Kaggle 上 Copy & Edit 或本地运行。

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

- 四个实验对比：模板 CNN、自建 CNN、冻结 VGG16、数据增强版
- 使用 image_dataset_from_directory 加载 25,000 张训练图（80/20 划分）
- Notebook 含代码、图表与逐步说明，可直接在 Kaggle 运行
- 生成竞赛提交文件 submission.csv

## 适用场景

- 学习 CNN 与迁移学习在二分类图像任务上的流程
- 在 Kaggle 上复现并继续调整猫狗分类实验
- 作为课程作业或机器学习入门实践参考

## 场景标签

`教程课程` `微调` · 领域:学习与行业

## 证据(README 行号)

> L6: Clasificación de imágenes de perros y gatos con redes neuronales convolucionales en Keras y TensorFlow. Es la prácti
> L8: Comparo cuatro experimentos, desde una CNN entrenada desde cero hasta VGG16 preentrenada con ImageNet. El modelo ele
> L20: 4. **Experimentos E0–E3:** arquitectura, entrenamiento, curvas de aprendizaje y conclusiones de cada uno.

## 星数曲线

```mermaid
xychart-beta
    title "chiissuu/cats-vs-dogs-cnn-transfer-learning 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `d4cb23c065f0` · [字段定义](../../DATASET.md)*
