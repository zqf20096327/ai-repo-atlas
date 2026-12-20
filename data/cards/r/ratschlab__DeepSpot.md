# ratschlab/DeepSpot

⭐ 109 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/ratschlab/DeepSpot) · [官网](https://www.medrxiv.org/content/10.1101/2025.02.09.25321567v3) · 组织维护

**从H&E病理图像预测空间转录组学基因表达的深度学习模型**

DeepSpot 是一个从 H&E 组织病理学图像预测空间转录组学的深度学习模型：将切片切分为 tile，每个 tile 对应一个 spot，用子 spot 集合与邻近 spot 集合建模局部形态与全局空间上下文，由预训练病理学基础模型提取特征后经基因预测头输出基因表达。支持 Visium spot 级分辨率（DeepSpot）与 Xenium 单细胞分辨率（DeepCell）。提供 conda/pip 安装、教程 notebook、预训练权重，以及约 8TB/3780 名 TCGA 患者的预测数据（HuggingFace 发布）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- deep-set 网络建模 spot 为子 spot 集合，融合局部形态与空间上下文
- 支持 Visium spot 级与 Xenium 单细胞级两种分辨率（DeepSpot/DeepCell）
- 提供 Visium 与 Xenium 数据上的预训练权重
- 公开 8TB、3780 样本、约 5600 万 spots 的 TCGA 预测数据

## 适用场景

- 从已有的 H&E 玻片生成虚拟空间转录组数据
- 对 TCGA 等病理图像做基因表达预测下游分析
- 基于预训练权重做推理而不重新训练

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L42: We introduce DeepSpot, a novel deep-learning model that predicts spatial transcriptomics from H&E images. DeepSpot 
> L47: **Workflow of DeepSpot**: H&E slides are first divided into tiles, each corresponding to a spot. For each spot, we 
> L73: **DeepSpot** for spatial transcriptomics at **spot** resolution:

## 星数曲线

```mermaid
xychart-beta
    title "ratschlab/DeepSpot 星数(近 5 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-26", "2026-12-02", "2026-12-20"]
    y-axis "stars" 105 --> 110
    line [106, 107, 108, 109, 109]
```

2026-11-21 106 → 2026-12-20 109（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `0369a3c2c927` · [字段定义](../../DATASET.md)*
