# GabeSimanjuntak/benchmark-tbs-rf-detr-vs-yolo

⭐ 14 · Python · 推送 2026-12-23 · [GitHub](https://github.com/GabeSimanjuntak/benchmark-tbs-rf-detr-vs-yolo) · 个人维护

**油棕果成熟度检测跨域基准：对比 RF-DETR 与 YOLO**

面向油棕鲜果串（FFB）成熟度检测的研究项目：将三个来自印尼和马来西亚工厂/种植园环境的公开数据集标注体系统一为 Unripe/Ripe 两类，用 Leave-One-Dataset-Out（LODO）策略评测 RF-DETR、YOLO11、YOLOv8 共四种模型配置，报告 mAP、Precision/Recall、推理延迟、FPS、模型体积等指标。附 Gradio 原型应用，支持上传图片选择模型与 fold 推理，README 注明其为研究原型而非生产系统。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个公开数据集的标注分类统一（类体系协调）
- LODO 跨域评测协议，三个 domain fold
- 报告检测精度与推理效率（延迟/FPS/参数量/内存）双维度指标
- Gradio 交互式演示覆盖 12 个模型-fold 组合

## 适用场景

- 研究跨域泛化下目标检测模型的精度与速度权衡
- 为油棕果成熟度检测选择检测模型提供实验数据参考
- 通过 Gradio 原型上传图片查看检测框与置信度

## 场景标签

`模型评测` `目标检测` · 领域:评测与运维

## 证据(README 行号)

> L11: This project investigates the cross-domain generalization of deep learning
> L128: The full benchmark results and their interpretation are documented in
> L233: - The application is a research prototype, not a production system for

## 星数曲线

```mermaid
xychart-beta
    title "GabeSimanjuntak/benchmark-tbs-rf-detr-vs-yolo 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-12", "2026-12-25", "2026-12-31"]
    y-axis "stars" 13 --> 17
    line [16, 15, 14, 14]
```

2026-12-01 16 → 2026-12-31 14（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `20726b802312` · [字段定义](../../DATASET.md)*
