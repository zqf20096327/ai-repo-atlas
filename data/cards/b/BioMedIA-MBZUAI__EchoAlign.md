# BioMedIA-MBZUAI/EchoAlign

⭐ 17 · Python · NOASSERTION · 推送 2026-12-09 · [GitHub](https://github.com/BioMedIA-MBZUAI/EchoAlign) · [官网](https://biomedia-mbzuai.github.io/EchoAlign/) · 组织维护

**心脏超声影像研究者：视频-报告对齐的超声心动图基础模型及评测代码**

EchoAlign 是在 159 个临床中心 287 万条超声心动图视频/图像上训练的视觉-语言基础模型，按心脏结构、视频、检查三层与报告文本对齐，用可见性矩阵把监督限制到实际显示该结构的视图。单个模型支持 62 项临床发现的检测、严重程度分级、测量估计与心脏结构分割。仓库发布模型权重（240.7M 参数）、Python 3.10/PyTorch 2.6.0 环境安装流程、五个公开基线模型的评测代码与复现脚本，许可证为 CC BY-NC 4.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在 2.87M 超声心动图视频/图像、159 个临床中心上训练的基础模型
- 分层报告对齐与可见性矩阵监督机制
- 一个模型覆盖 62 项发现的检测、分级、测量与分割
- 内置 EchoPrime/PanEcho/EchoCLIP/EchoJEPA/EchoFM 五个基线的评测管线

## 适用场景

- 对超声心动图视频做零散发现检测与严重程度分级
- 在 MIMIC-IV-Echo、CardioBench 等公开数据集上复现论文评测
- 用线性探针在 832 维表示上做自定义分类/回归任务
- 在 CAMUS、EchoNet 系列数据上训练心脏腔室分割头

## 场景标签

`模型评测` `多模态` · 领域:评测与运维

## 证据(README 行号)

> L31: Echocardiography assesses the structure and function of the heart. Cardiologists read each study across several sta
> L35: - **Multilevel report alignment:** EchoAlign aligns each cardiac structure, video and study with its own report tex
> L60: The code was tested with Python 3.10 in a Conda environment, PyTorch 2.6.0, and ffmpeg.

## 星数曲线

```mermaid
xychart-beta
    title "BioMedIA-MBZUAI/EchoAlign 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-10", "2026-12-20", "2026-12-22", "2026-12-27", "2027-01-01", "2027-01-02"]
    y-axis "stars" 10 --> 18
    line [11, 12, 13, 14, 15, 16, 17, 17]
```

2026-12-03 11 → 2027-01-02 17（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `4630226c9da1` · [字段定义](../../DATASET.md)*
