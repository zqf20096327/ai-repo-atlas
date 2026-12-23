# christopherohit/CarInspectionDamage

⭐ 24 · Python · 推送 2026-12-14 · [GitHub](https://github.com/christopherohit/CarInspectionDamage) · [官网](https://christopherohit.github.io/CarInspectionDamage/) · 个人维护

**基于 YOLO/Detectron2 的车辆损伤检测与定损流水线**

端到端计算机视觉流水线：车辆检测与模糊检查、部件检测、视角分类、品牌型号识别、损伤实例分割，并通过 AIEstimate 接口依据损伤估算维修费用。模型基于 YOLO 与 Detectron2 构建，经 Flask-RESTful API、CLI 脚本与图像/视频可视化演示三种方式使用。README 附 VeHIDE 数据集（13,945 张图、32,000+ 实例标注、8 类损伤）信息、论文与会议发表记录。安装通过 pip 安装 requirements（含 GPU 版本），支持 docker-compose 部署。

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

- 8 个 REST 端点覆盖车辆区域检测、部件检测、损伤分割与维修费用估算
- VeHIDE 数据集：13,945 张车辆图像、32,000+ 实例标注、8 类损伤
- 提供 Flask API、CLI（Base64 图像输入）与图像/视频可视化演示
- 提供 GPU 版依赖清单与 docker-compose 部署方式

## 适用场景

- 对车辆照片自动检测损伤部位并做实例分割
- 根据检测到的部件损伤估算维修费用
- 通过 API 集成车辆外观检查流程
- 识别车辆品牌型号与拍摄视角

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L10: An end-to-end computer vision pipeline for automated vehicle damage inspection, part detection, instance segmentati
> L59: |`/AIEstimate`|`AIPredictCost`|Estimate repair cost from detected part damage|

## 星数曲线

```mermaid
xychart-beta
    title "christopherohit/CarInspectionDamage 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-23"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-12-12 24 → 2026-12-23 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `be562914a0b8` · [字段定义](../../DATASET.md)*
