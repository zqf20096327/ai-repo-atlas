# MIC-DKFZ/image_classification

⭐ 67 · Python · Apache-2.0 · 推送 2026-11-13 · [GitHub](https://github.com/MIC-DKFZ/image_classification) · 组织维护

**面向视觉预测任务的 PyTorch 训练框架，支持分类与回归**

GloViTa 是一个基于 PyTorch 的视觉训练栈，覆盖图像分类、图像回归、预计算特征训练、bag-of-features MIL 与视频模型。接口以类型化 Python 配置为核心，CLI 由 pydantic schema 通过 tyro 自动生成，运行时状态写入磁盘以支持复现。提供训练、推理评估、特征提取、MIL bag 提取、UMAP 绘图与解释等安装命令；支持 wandb/mlflow 日志后端、类别不平衡处理与中断续训。安装需环境中已有兼容的 PyTorch。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 训练/推理/特征提取/MIL bag 提取/UMAP/解释共 8 个安装命令
- 类型化配置驱动，CLI 由 pydantic schema 经 tyro 生成
- 支持 wandb 与 MLflow 日志后端，基础安装不强制依赖
- 完整续训机制：恢复模型、优化器、RNG 状态并精确复现

## 适用场景

- 在 CIFAR-10 等标准图像数据集上从零训练分类模型
- 对 3D 医学体数据做 MIL bag 特征提取与训练
- 用 chest_x_ray14 等数据集训练多标签分类并按 F1/AUROC 选最佳检查点

## 场景标签

 · 领域:计算机视觉/深度学习训练

## 证据(README 行号)

> L1: A PyTorch framework for classification and regression of images, volumes, timeseries and videos including various fi
> L5: GloViTa is a PyTorch training stack for whole-sample vision prediction:

## 星数曲线

```mermaid
xychart-beta
    title "MIC-DKFZ/image_classification 星数(近 3 点)"
    x-axis ["2026-10-31", "2026-11-27", "2026-12-03"]
    y-axis "stars" 65 --> 68
    line [66, 67, 67]
```

2026-10-31 66 → 2026-12-03 67（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `c9dac6654f52` · [字段定义](../../DATASET.md)*
