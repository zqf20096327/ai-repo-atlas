# phd-benel/MPID

⭐ 42 · MIT · 推送 2026-12-16 · [GitHub](https://github.com/phd-benel/MPID) · [官网](https://f1000research.com/articles/14-141) · 组织维护 · 中文 README

**面向无人机电力巡检研究的开源绝缘子检测数据集**

MPID 是一个融合多个公开数据集构建的绝缘子图像数据集，包含 4,807 张真实无人机巡检图像和 7,850 个标注实例，覆盖玻璃、陶瓷、复合三类绝缘子，含正常与异常样本。标注以 YOLOv7 格式导出，按绝缘子类型分三个文件夹组织，通过 Google Drive 与 Zenodo 下载。数据整合自 CPLID、IDID、STN-PLAD 等来源，采用预训练模型半自动标注加人工校验流程构建，关联论文为 APF-YOLOV8。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 4,807 张真实无人机图像、7,850 个标注实例，三类绝缘子
- 统一 YOLOv7 标注格式，按类型分文件夹组织
- 整合 CPLID、IDID、STN-PLAD 等 9 个公开数据来源
- 覆盖不同天气、季节、光照与拍摄角度条件

## 适用场景

- 训练多类别绝缘子目标检测模型
- 开展无人机输电线路巡检算法研究
- 做跨数据集评估与域泛化实验

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L3: **An open-source multi-type insulator dataset containing 4,807 real-world UAV images and 7,850 annotated instances o
> L16: MPID stands for **Merged Public Insulator Dataset**. It is an open-source dataset of real-world multi-type insulato
> L35: MPID contains **4,807 images and 7,850 annotated insulator instances**.

## 星数曲线

```mermaid
xychart-beta
    title "phd-benel/MPID 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-20"]
    y-axis "stars" 41 --> 43
    line [42, 42]
```

2026-12-18 42 → 2026-12-20 42（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `d4a347324e32` · [字段定义](../../DATASET.md)*
