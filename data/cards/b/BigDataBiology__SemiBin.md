# BigDataBiology/SemiBin

⭐ 178 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/BigDataBiology/SemiBin) · [官网](https://semibin.rtfd.io/) · 组织维护

**给微生物组科研者做宏基因组 binning 的深度学习命令行工具**

SemiBin 是用于宏基因组 binning 的命令行工具，基于自监督深度学习（Siamese 神经网络），支持短读长与长读长数据。输入为 contigs 与 BAM 文件（或 strobealign-aemb 的丰度信息），提供单样本、共组装与多样本 binning 子命令，并内置 12 种环境预设模型，也可为新样本训练模型复用。安装支持 pixi（含 GPU 支持）、conda/bioconda 与源码 pip 安装；源码安装需 Bedtools、Hmmer 依赖，新模型训练耗时且占用较多磁盘空间。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自监督对比学习训练 binning 模型，覆盖短读长与长读长
- 内置 12 种环境预设模型，一行命令产出 bins
- 长读长采用 ensemble DBSCAN 算法（自 1.4 版）
- 支持 strobealign-aemb 丰度信息作为输入

## 适用场景

- 对人肠道等宏基因组样本做单样本 binning 获得 MAGs
- 多样本宏基因组数据的联合 binning
- 对长读长组装的 contigs 进行 binning
- 同环境大量样本时训练模型并复用

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L9:  SemiBin is a command tool for metagenomic binning with deep learning, handles both short and long reads.
> L15: > Pan, S.; Zhu, C.; Zhao, XM.; Coelho, LP. A deep siamese neural network improves metagenome-assembled genomes in m

## 星数曲线

```mermaid
xychart-beta
    title "BigDataBiology/SemiBin 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-16", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 174 --> 179
    line [175, 176, 177, 178, 178]
```

2026-11-27 175 → 2026-12-26 178（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `75ad6911fb60` · [字段定义](../../DATASET.md)*
