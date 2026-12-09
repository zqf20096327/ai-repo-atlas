# ratschlab/DeepSpot

⭐ 109 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/ratschlab/DeepSpot) · [官网](https://www.medrxiv.org/content/10.1101/2025.02.09.25321567v3) · 组织维护

**从H&E病理图像预测空间转录组基因表达的深度学习模型**

DeepSpot 是一个从 H&E 组织病理学图像预测空间转录组的深度学习模型：切片按 spot 切分为 tile，用 deep-set 网络将子图块与邻近 spot 作为 bag 建模局部形态与空间上下文，基于预训练病理基础模型提取特征后由基因预测头输出基因表达。支持 Visium spot 级与 Xenium 单细胞级（DeepCell）分辨率，提供 conda/pip 安装、训练与推理 notebook、预训练权重，并发布 3780 例 TCGA 样本约 7TB 的预测数据。使用前需自行下载基础模型权重并同意其条款。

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

- 从 H&E 图像预测空间基因表达，支持 Visium spot 级与 Xenium 单细胞级分辨率
- 利用预训练病理基础模型（UNI/Hoptimus0/Phikon）提取 tile 特征
- 提供预训练权重及 3780 样本、56M spots 的 TCGA 预测数据集
- 提供数据预处理、训练、推理的 notebook 教程与玩具示例

## 适用场景

- 只有 H&E 切片没有空间转录组数据时生成虚拟空间转录组
- 在 TCGA 等大规模病理切片上批量预测基因表达用于癌症研究
- 用预训练模型直接推理，跳过训练环节

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L42: We introduce DeepSpot, a novel deep-learning model that predicts spatial transcriptomics from H&E images. DeepSpot 
> L47: **Workflow of DeepSpot**: H&E slides are first divided into tiles, each corresponding to a spot. For each spot, we 
> L73: **DeepSpot** for spatial transcriptomics at **spot** resolution:

## 星数曲线

```mermaid
xychart-beta
    title "ratschlab/DeepSpot 星数(近 6 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-23", "2026-11-26", "2026-12-02", "2026-12-09"]
    y-axis "stars" 104 --> 110
    line [105, 106, 107, 108, 109, 109]
```

2026-11-10 105 → 2026-12-09 109（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `3327db5cc980` · [字段定义](../../DATASET.md)*
