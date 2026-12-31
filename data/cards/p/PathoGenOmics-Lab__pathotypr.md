# PathoGenOmics-Lab/pathotypr

⭐ 13 · Rust · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/PathoGenOmics-Lab/pathotypr) · [官网](https://pathogenomics-lab.github.io/pathotypr/) · 组织维护

**用机器学习与 SNP 标记对基因组进行谱系分类的工具包**

pathotypr 是一个 Rust 工具包，将微生物基因组分类为谱系并对用户自定义标记面板进行基因分型，支持组装基因组（FASTA）与原始测序读段（FASTQ），可在单台笔记本上运行。核心命令包括 train（训练随机森林分类器）、predict（用训练模型分配谱系）、classify（在组装上调用 SNP/MNV/小 indel 标记）、split-fastq（无比对基因分型）和 match（查找最近参考基因组）。通过 Bioconda 安装，另提供 macOS/Linux/Windows 桌面 GUI 安装包。作者注明仅在结核分枝杆菌复合群上验证过，其他物种属探索性使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- train 命令从带标签基因组构建随机森林分类器
- 支持 FASTA 组装与 FASTQ 原始读段两种输入
- 随附 MTBC 标记面板（3,707 个谱系 SNP）与预训练模型（Zenodo 发布）
- 提供原生桌面 GUI 安装包（macOS/Linux/Windows）

## 适用场景

- 对结核分枝杆菌复合群样本做谱系分类
- 用 WHO 耐药目录标记对面板进行基因分型
- 从原始读段做无比对基因分型
- 训练自定义标记面板的分类器用于其他微生物

## 场景标签

 · 领域:生命科学/基因组监测

## 证据(README 行号)

> L23: pathotypr is a Rust toolkit that classifies microbial genomes into lineages and genotypes them against user-defined
> L29: |**`train`**|Build a Random Forest classifier from labeled genomes|FASTA|docs|
> L30: |**`predict`**|Assign lineages using a trained model|FASTA + model|docs|

## 星数曲线

```mermaid
xychart-beta
    title "PathoGenOmics-Lab/pathotypr 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-31"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-01 13 → 2026-12-31 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `8e0fc7357415` · [字段定义](../../DATASET.md)*
