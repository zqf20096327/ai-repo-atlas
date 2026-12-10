# satellite-image-deep-learning/model-training-and-deployment

⭐ 75 · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/satellite-image-deep-learning/model-training-and-deployment) · 个人维护

**遥感影像深度学习训练与部署的资源清单**

以链接列表形式组织的学习资源集：前半部分汇总卫星/航空影像模型训练的最佳实践与教程（多波段数据适配、迁移学习、图像切片与增广、数据集规模、评价指标等），后半部分按部署路径分类（REST API 封装、gRPC、TorchServe、框架专属服务）并收录 Colab/Kaggle 等 GPU 环境。本体为资源索引，不含可运行代码，无安装步骤。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 训练最佳实践条目：多波段通道适配、切片处理、增广与批量大小建议
- 评价指标详解：Precision/Recall/F1/IoU/mAP 及其在目标检测中的适用性
- 部署路径分类收录：REST API、gRPC、TorchServe、框架专属服务
- 列出 Google Colab、Kaggle、lightning.ai 等免费/付费 GPU 环境

## 适用场景

- 入门卫星影像深度学习时查找训练教程
- 训练好的模型需要部署为推理 API 时找参考实现
- 选择目标检测/分割任务的评价指标时查阅定义

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L5:  Training and deployment of deep learning models applied to satellite and aerial imagery.
> L9: # Model training best practice
> L87: # Model deployment

## 星数曲线

```mermaid
xychart-beta
    title "satellite-image-deep-learning/model-training-and-deployment 星数(近 3 点)"
    x-axis ["2026-11-11", "2026-11-23", "2026-12-10"]
    y-axis "stars" 73 --> 76
    line [74, 75, 75]
```

2026-11-11 74 → 2026-12-10 75（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `e5630a08f9e2` · [字段定义](../../DATASET.md)*
