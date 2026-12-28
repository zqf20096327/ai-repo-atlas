# MJAHMADEE/Cataract-LMM

⭐ 18 · Jupyter Notebook · NOASSERTION · 推送 2026-10-31 · [GitHub](https://github.com/MJAHMADEE/Cataract-LMM) · [官网](https://mjahmadee.github.io/Cataract-LMM/) · 组织维护

**白内障手术视频分析框架：分割、分期识别与技能评估**

基于 PyTorch 的手术视频深度学习框架，覆盖四类任务：手术器械实例分割（YOLO v8/11、Mask R-CNN、SAM/SAM2）、11 阶段手术流程识别（Video Transformer、TeCNO 等）、手术技能评估（TimeSformer 等多模态模型）与 GPU 加速视频处理。提供 Model Zoo 基线指标、YAML 配置、Poetry/Conda/Docker 三种部署方式，配套 Hugging Face 上的 CC BY-NC-ND 数据集；代码与数据集均禁止商业用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四类任务统一框架：实例分割、分期识别、技能评估、视频处理
- Model Zoo 给出各模型 mAP/准确率等基线指标
- 支持 Poetry、Conda、Docker（GPU 直通）三种安装部署方式
- 附 Hugging Face 开放数据集与 Nature Scientific Data 论文

## 适用场景

- 对白内障手术视频做器械分割与手术阶段识别
- 训练与对比手术技能评估模型基线
- 搭建多中心手术视频处理流水线

## 场景标签

`图像视频处理` `目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L22: **A comprehensive, production-ready framework for multi-task deep learning in surgical video analysis, featuring in
> L30: - **Surgical Instance Segmentation** using YOLO, Mask R-CNN, and SAM architectures

## 星数曲线

```mermaid
xychart-beta
    title "MJAHMADEE/Cataract-LMM 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-18", "2026-12-28"]
    y-axis "stars" 16 --> 19
    line [17, 18, 18]
```

2026-11-29 17 → 2026-12-28 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `b09aa0ed4bf5` · [字段定义](../../DATASET.md)*
