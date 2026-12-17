# satellite-image-deep-learning/model-training-and-deployment

⭐ 75 · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/satellite-image-deep-learning/model-training-and-deployment) · 个人维护

**面向遥感影像的深度学习训练与部署教程链接清单**

卫星与航空影像深度学习主题的策展清单：汇总训练最佳实践（多波段数据适配、迁移学习、大图切分、数据增广）、评价指标定义、大图滑窗推理与拼接方案、云端 GPU 环境（Colab/Kaggle/lightning.ai/AWS），以及 REST API、gRPC、TorchServe 等模型部署方式的项目与教程链接。内容以条目列表组织，多数条目指向外部教程或第三方开源项目；文中声明 TorchServe 已不再活跃维护。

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

- 覆盖多波段影像训练适配、迁移学习、数据增广等训练实践条目
- 整理 precision/recall/IoU/mAP 等指标定义及适用范围
- 列出滑窗推理、预测拼接与 sahi 边界框合并方案
- 按 REST API、gRPC、TorchServe 分类汇总部署项目链接

## 适用场景

- 入门卫星影像深度学习时查找训练实践教程
- 为大图推理选择切分与预测合并方案
- 选型遥感模型的云端 GPU 训练环境
- 查找将训练好的模型封装为 API 部署的参考项目

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L5:  Training and deployment of deep learning models applied to satellite and aerial imagery.
> L9: # Model training best practice
> L88: # Model deployment

## 星数曲线

```mermaid
xychart-beta
    title "satellite-image-deep-learning/model-training-and-deployment 星数(近 3 点)"
    x-axis ["2026-11-18", "2026-11-23", "2026-12-17"]
    y-axis "stars" 73 --> 76
    line [74, 75, 75]
```

2026-11-18 74 → 2026-12-17 75（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `a6ad873c02de` · [字段定义](../../DATASET.md)*
