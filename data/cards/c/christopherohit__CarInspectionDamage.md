# christopherohit/CarInspectionDamage

⭐ 24 · Python · 推送 2026-12-14 · [GitHub](https://github.com/christopherohit/CarInspectionDamage) · [官网](https://christopherohit.github.io/CarInspectionDamage/) · 个人维护

**基于 YOLO 与 Detectron2 的车辆损伤自动检测与定损流水线**

面向车辆定损场景的端到端计算机视觉流水线：输入车辆图像/视频，依次完成车辆检测与模糊校验、部位/角落/品牌型号识别、损伤实例分割与维修成本估算。基于 YOLO 与 Detectron2 构建，通过 Flask-RESTful API 暴露 8 个检测端点，另提供 CLI（接收 Base64 图像输入）与图像/视频可视化 Demo。安装依赖走 requirements.txt，支持 GPU 版依赖文件与 docker-compose 部署。曾获 AI Award 2022 Top 10，并发布 VeHIDE 数据集论文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 个 REST 端点覆盖检测、分割、视角分类与成本估算
- 基于 VeHIDE 数据集（13,945 张图、32,000+ 标注、8 类损伤）
- 提供 API、CLI 与实时图像/视频可视化三种使用入口
- 支持 GPU 依赖文件与 docker-compose 一键部署

## 适用场景

- 车险理赔中自动识别车辆损伤部位并估算维修成本
- 通过 API 批量检测送修车辆的损伤区域
- 用视频 Demo 可视化查看损伤分割结果

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L10: An end-to-end computer vision pipeline for automated vehicle damage inspection, part detection, instance segmentati
> L55: |`/AIEstimate`|`AIPredictCost`|Estimate repair cost from detected part damage|

## 星数曲线

```mermaid
xychart-beta
    title "christopherohit/CarInspectionDamage 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-16"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-12-12 24 → 2026-12-16 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `32dc8948640d` · [字段定义](../../DATASET.md)*
