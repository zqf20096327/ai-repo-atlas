# AimadLakSD/construction-drawing-datasets

⭐ 7 · Python · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/AimadLakSD/construction-drawing-datasets) · 个人维护

**施工/建筑图纸公开数据集编目：109 个来源的规模、许可与坑**

一份人工整理的数据集目录：收录 109 个公开施工与建筑图纸来源，逐条记录内容、下载页数统计、许可条款（是否允许商用/转载）、图例页数量与下载注意事项，并给出 FloorPlanCAD、CubiCasa5K、P&ID、电路图等分组表格。只提供链接与许可信息，不存储任何图纸文件；数据以 sources.csv 提供，两张图表由脚本从 CSV 生成。面向两类读者：在图纸上训练或测试模型的研究者，以及需要真实图纸试用工具的工程师。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 109 个公开图纸来源，含数量统计与许可逐条标注
- 每个条目记录 commercial/pictures 使用标志与具体许可名
- 记录每条数据的 Trap 注意事项（缺失许可、伪标签、损坏文件等）
- 以 sources.csv 提供全部条目，图表由脚本生成

## 适用场景

- 为符号识别模型挑选带标注、可商用的图纸数据集
- 查找带图例页的多专业成套真实图纸
- 试用工具前先核对数据集许可是否允许商用

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L3: A catalogue of 109 public sources of construction and architectural drawings: what each one
> L9: - **People who train or test models on drawings** and need to know which sets are labelled, which
> L11: - **People who need real sheets to try a tool on**: full multi-trade building sets, standard

## 星数曲线

```mermaid
xychart-beta
    title "AimadLakSD/construction-drawing-datasets 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 6 --> 8
    line [7, 7]
```

2026-12-10 7 → 2026-12-12 7（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `ddbd90079fad` · [字段定义](../../DATASET.md)*
