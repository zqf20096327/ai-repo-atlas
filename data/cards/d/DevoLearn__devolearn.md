# DevoLearn/devolearn

⭐ 54 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/DevoLearn/devolearn) · 个人维护

**面向胚胎深度学习研究的预训练模型库**

为 C. elegans 胚胎的图像分析提供开箱即用的 PyTorch 预训练模型集合，覆盖细胞膜与细胞核分割、细胞谱系种群数量预测，以及 GAN 合成胚胎图像；支持对图片与视频批量推理，可将质心、预测结果导出为 CSV。README 附带示例 notebook、数据集来源表与 HuggingFace 在线体验空间，通过 pip 安装即可调用。维护者为三名研究者，并提供 Slack 社区入口。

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

- 细胞膜/细胞核分割模型，支持图片与视频输入
- 细胞谱系种群数量预测，结果可导出 CSV 与绘图
- 预训练 GAN 可批量生成合成胚胎图像
- 提供 Colab notebook 与 HuggingFace 在线空间

## 适用场景

- 对线虫胚胎延时视频做细胞分割与质心追踪
- 估计胚胎中的细胞谱系种群规模并出图
- 批量生成合成胚胎图像用于研究
- 复现论文中的胚胎图像分析流程

## 场景标签

`数据分析` `目标检测` `图像生成` · 领域:效率与自动化

## 证据(README 行号)

> L30: seg_pred = segmentor.predict(image_path = "sample_data/images/seg_sample.jpg")
> L104: model = lineage_population_model(device = "cpu")

## 星数曲线

```mermaid
xychart-beta
    title "DevoLearn/devolearn 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-23"]
    y-axis "stars" 53 --> 55
    line [54, 54]
```

2026-12-19 54 → 2026-12-23 54（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `0a3eb97d8307` · [字段定义](../../DATASET.md)*
