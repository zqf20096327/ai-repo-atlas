# phd-benel/PowerLine-MTYOLO

⭐ 19 · 推送 2026-12-16 · [GitHub](https://github.com/phd-benel/PowerLine-MTYOLO) · [官网](https://www.mdpi.com/2504-446X/9/7/505) · 个人维护 · 中文 README

**面向无人机电力巡检的多任务 YOLO：同时完成电缆分割与断股检测**

基于 A-YOLOM 架构与 YOLOv8 的单阶段多任务模型，在网络中引入 SDPM、HAD、EFR 与 Shape-Aware WiseIoU Loss 四个组件，同一前向过程输出电缆像素级分割结果与断股缺陷检测结果，替代分别运行两个模型的路径。配套发布 MPCD 数据集（1,871 张图像、2,501 个分割标注、1,906 个断股标注，由 5 个 Roboflow 公开数据集聚合重标注）、预训练的 NANO 权重与 Google Colab 复现笔记本；源码经 Google Drive 分发，采用 AGPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单阶段多任务：同时输出电缆分割掩码与断股检测框
- MPCD 数据集：由 5 个公开数据集聚合重标注，含 1,871 张图像
- 提供预训练 PowerLine-MTYOLO-NANO 权重与 Google Colab 复现管线
- 论文发表于 MDPI Drones (2025)

## 适用场景

- 无人机巡检图像中自动分割电力电缆并检出断股
- 输电线路结构缺陷的自动化监测研究
- 多任务目标检测与实例分割方法的科研复现

## 场景标签

`目标检测` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L19: **PowerLine-MTYOLO** addresses this challenge through a lightweight, one-stage multitask YOLO framework that simult
> L21: - **Power cable segmentation:** Pixel-level segmentation of power transmission cables.
> L22: - **Broken strand detection:** Detection of broken or damaged cable strands.
> L40: - Experimental improvements over A-YOLOM, reaching up to **+10.68% mAP50** and **+1.7% IoU**.

## 星数曲线

```mermaid
xychart-beta
    title "phd-benel/PowerLine-MTYOLO 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-02", "2026-12-26"]
    y-axis "stars" 16 --> 20
    line [17, 18, 19, 19]
```

2026-11-27 17 → 2026-12-26 19（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `33b2b64a115b` · [字段定义](../../DATASET.md)*
