# vovod/pytorch-who-is-that-pokemon

⭐ 15 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/vovod/pytorch-who-is-that-pokemon) · 个人维护

**PyTorch 宝可梦第一代 151 类图像分类器**

基于 torchvision 模型的宝可梦第一代 151 类图像分类项目：自建爬虫脚本 simp.py 采集数据，经 convert.py 转 png、gen.py 做数据增强至每类 100 张，transform.py/preprocess.py 完成预处理；在 Kaggle 上用 resnet18 训练（约 68.8% 准确率）并升级了 EfficientNetV2 版本（约 69.3%）；提供 predict.py 验证集预测与 predict_single.py 单图预测，另附 gui_predict 图形界面预测工具。适合学习图像分类流程的个人使用者。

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

- 151 类 Gen1 宝可梦图像分类，resnet18 约 68.8%、EfficientNetV2 约 69.3% 准确率
- 提供 simp.py 爬虫工具自建数据集，并用 gen.py 做类别均衡增强
- 提供 predict_single.py 单图预测与 gui_predict 图形界面预测

## 适用场景

- 想跑通一个完整图像分类训练流程的学习项目
- 对宝可梦图片做单图识别预测
- 复用其数据采集与增强脚本处理自己的分类数据

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L2: #### All 151 classes of pokemon Generation 1 classification with torch-vision model.
> L38: I used resnet18 model from `torchvision.models` for training on KAGGLE.

## 星数曲线

```mermaid
xychart-beta
    title "vovod/pytorch-who-is-that-pokemon 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-24 15 → 2026-12-25 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `1b581d193021` · [字段定义](../../DATASET.md)*
