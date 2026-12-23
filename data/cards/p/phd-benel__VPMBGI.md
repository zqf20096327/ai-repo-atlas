# phd-benel/VPMBGI

⭐ 10 · 推送 2026-12-16 · [GitHub](https://github.com/phd-benel/VPMBGI) · [官网](https://link.springer.com/chapter/10.1007/978-3-031-54318-0_27) · 组织维护 · 中文 README

**给输电线路巡检研究者提供越南公开破损玻璃绝缘子检测数据集**

VPMBGI 是面向高压输电线路巡检的公开数据集，从多个越南公开来源合并约 1,010 张标注图像，覆盖地面巡检、直升机与无人机采集的真实场景，采用矩形边界框标注破损玻璃绝缘子缺陷，导出为 YOLOv7 兼容格式（经 Roboflow 平台处理）。数据经清洗、人工标注与标注质量控制流程构建，通过 GitHub Releases 下载，图像采用 CC BY 4.0 许可。README 提供中英双语说明、样例图与相关论文引用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 约 1,010 张带边界框标注的破损玻璃绝缘子图像
- YOLOv7 格式标注，经 Roboflow 平台导出
- 涵盖地面、直升机、无人机三类巡检采集方式
- 数据集图像采用 CC BY 4.0 许可

## 适用场景

- 训练和评测电力巡检缺陷目标检测模型
- 研究无人机电力基础设施监测中的小目标检测
- 作为电网异常检测研究的基准数据源

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L3: **VPMBGI** is a public dataset for broken glass insulator detection in high-voltage power transmission lines. It con
> L122: **VPMBGI（Vietnamese Public Merged Dataset for Broken Glass Insulator Detection）** 是一个面向高压输电线路巡检的公开计算机视觉数据集，主要用于玻璃绝

## 星数曲线

```mermaid
xychart-beta
    title "phd-benel/VPMBGI 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-23"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-18 10 → 2026-12-23 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `76d57f14233a` · [字段定义](../../DATASET.md)*
