# bhimrazy/diabetic-retinopathy-detection

⭐ 21 · Jupyter Notebook · MIT · 推送 2026-12-30 · [GitHub](https://github.com/bhimrazy/diabetic-retinopathy-detection) · [官网](https://lightning.ai/bhimrajyadav/studios/diabetic-retinopathy-detection-utilizing-multiprocessing-for-processing-large-datasets-and-transfer-learning-to-fine-tune-deep-learning-models) · 个人维护

**眼底照片糖网病变分级训练流水线与 Gradio 演示**

基于 PyTorch Lightning 的糖网病变（EyePACS）分级流水线：并行下载 Kaggle 大图像集，多线程预处理（裁剪视网膜区域、缩放至 512×512），通过迁移学习微调预训练骨干（默认 DenseNet-169，可选 DenseNet/ResNet/ViT）预测五个分级，用类权重交叉熵应对类别不平衡，训练过程记录到 TensorBoard，并提供 Gradio 演示输出各级别置信度。README 声明属研究与学习项目，未经临床验证。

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

- 并行下载与多线程预处理大规模眼底图像（默认 32 workers）
- 迁移学习微调 DenseNet/ResNet/ViT 预训练骨干，预测五个 DR 分级
- 类权重交叉熵或加权采样处理类别不平衡
- TensorBoard 记录验证指标（含二次加权 kappa）与最佳检查点

## 适用场景

- 在 EyePACS 数据集上训练糖网病变分级模型
- 上传眼底照片获取各分级置信度的演示
- 学习大数据集并行预处理与迁移学习流程

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L20: A PyTorch Lightning pipeline for the Kaggle diabetic retinopathy (EyePACS) dataset. It downloads and preprocesses t
> L31: - **Demo.** A Gradio app shows a confidence for each grade.

## 星数曲线

```mermaid
xychart-beta
    title "bhimrazy/diabetic-retinopathy-detection 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-12-31 21 → 2027-01-02 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `af1a967e90db` · [字段定义](../../DATASET.md)*
