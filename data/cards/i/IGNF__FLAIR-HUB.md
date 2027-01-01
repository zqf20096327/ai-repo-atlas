# IGNF/FLAIR-HUB

⭐ 57 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/IGNF/FLAIR-HUB) · [官网](https://ignf.github.io/FLAIR/FLAIR-HUB/flairhub.html) · 组织维护

**面向科研人员的 FLAIR-HUB 多模态遥感影像语义分割训练与推理代码**

法国 IGN 发布的 FLAIR-HUB 数据集配套 UperFuse 模型实现：支持航空影像、Sentinel-1/2 时序、SPOT、地形与历史航拍六种模态的多模态融合训练，覆盖土地覆盖与作物制图任务及多任务学习。提供 conda/pip 安装、YAML 配置驱动的训练与推理入口、大区域推理工具，附基线结果表与 Hugging Face 数据集下载 GUI。需 GPU 版 PyTorch。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六模态对齐数据集（2,822 个 ROI、241,100 个 patch、约 750GB）
- 多模态融合与多任务学习的训练/推理/指标计算入口
- flairhub_zonal 大区域预训练模型推理工具
- 附带数据集浏览与子集下载的桌面 GUI

## 适用场景

- 在法国高分辨率多传感器影像上训练土地覆盖分割模型
- 复现论文中多模态融合与基线对比实验
- 对大区域执行预训练模型的推理制图

## 场景标签

`科研工具` `多模态` `模型训练` · 领域:学习与行业

## 证据(README 行号)

> L27: This repository is built on top of the **FLAIR-HUB** dataset, the largest multi-sensor land cover dataset with very
> L63: #### :file_folder: src/flair_hub --> used to train, infer models, calculate metrics, at the patch level.

## 星数曲线

```mermaid
xychart-beta
    title "IGNF/FLAIR-HUB 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-22", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 53 --> 58
    line [54, 55, 56, 57, 57]
```

2026-12-03 54 → 2027-01-01 57（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `7cec32caf82e` · [字段定义](../../DATASET.md)*
