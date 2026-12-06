# AxisCommunications/axis-model-zoo

⭐ 39 · C · Apache-2.0 · 推送 2026-11-24 · [GitHub](https://github.com/AxisCommunications/axis-model-zoo) · 组织维护

**Axis 网络摄像头可用的机器学习模型集合清单**

Axis Communications 维护的模型集合，收录可在 Axis 网络摄像头（ARTPEC-7/8/9、CV25、CV75 等平台）上运行推理的模型，涵盖图像分类与目标检测两类，并给出各平台上的速度与精度测量值。模型文件及公开的 ckpt 链接随仓库提供，随 AXIS OS 版本更新速度数据；附带 model_performance_tester.py 脚本，通过 SSH 调用 larod-client 在相机上测量推理时间。README 注明这些模型非生产级，仅用于对比与演示。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按相机平台（ARTPEC-7/8/9、CV25、CV75）列出图像分类与目标检测模型的速度/精度数据
- 提供模型文件与公开 ckpt 链接用于继续训练
- model_performance_tester.py 通过 SSH 调用 larod-client 测量推理时间
- YOLOv5/YOLOv8 模型文件按 Ultralytics 许可条款以 AGPL-3.0-only 提供

## 适用场景

- 为 Axis 相机上的计算机视觉应用选取兼容模型
- 在自有相机上对比不同模型的推理速度与精度
- 基于公开 ckpt 继续训练适配自己场景的模型

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L5: Axis network cameras can be used for computer vision applications and can run machine learning models to make infere
> L14: ## Models

## 星数曲线

```mermaid
xychart-beta
    title "AxisCommunications/axis-model-zoo 星数(近 3 点)"
    x-axis ["2026-11-06", "2026-11-19", "2026-12-06"]
    y-axis "stars" 37 --> 40
    line [38, 39, 39]
```

2026-11-06 38 → 2026-12-06 39（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `0ea8fa22dd89` · [字段定义](../../DATASET.md)*
