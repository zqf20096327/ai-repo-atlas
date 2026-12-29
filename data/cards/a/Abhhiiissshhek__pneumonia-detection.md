# Abhhiiissshhek/pneumonia-detection

⭐ 15 · Python · MIT · 推送 2026-11-24 · [GitHub](https://github.com/Abhhiiissshhek/pneumonia-detection) · 个人维护

**从胸部 X 光片分类正常/肺炎的深度学习检测项目**

基于 PyTorch 与 ImageNet 预训练 ResNet18 迁移学习的肺炎检测项目：输入 X 光图像，输出 Normal/Pneumonia 分类与置信度，并以 Grad-CAM 热力图解释预测依据。训练侧处理约 3:1 的类别不平衡（反频率加权损失），并采用召回优先阈值策略（默认验证召回 95%）。提供可安装包、CLI、Python API、Streamlit Web 应用、19 个 pytest 测试、GitHub Actions CI 与 Dockerfile。数据为 Kaggle 约 5,800 张广州某医院 1–5 岁儿童胸片，作者声明为教学项目、非医疗器械。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ResNet18 迁移学习，支持 head/layer4/all 三种微调模式
- Grad-CAM 热力图可视化（PyTorch hooks 从零实现）
- 召回优先阈值：降至验证召回 ≥ 95% 并存入 checkpoint
- 19 个 pytest 测试、GitHub Actions CI 与 Dockerfile

## 适用场景

- 对胸部 X 光图像做肺炎/正常二分类预测
- 学习医学影像分类的完整 ML 流水线
- 在教学场景演示类别不平衡与可解释性处理

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L10: An end-to-end deep learning project that classifies chest X-rays as **Normal** or **Pneumonia** using transfer lear
> L12: It covers the whole ML lifecycle: a reproducible data pipeline, class-imbalance-aware training, honest evaluation o
> L143: - This is an educational project, **not a medical device**.

## 星数曲线

```mermaid
xychart-beta
    title "Abhhiiissshhek/pneumonia-detection 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-11-30 15 → 2026-12-29 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `016be66aa0fa` · [字段定义](../../DATASET.md)*
