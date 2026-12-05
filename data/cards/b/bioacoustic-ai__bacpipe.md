# bioacoustic-ai/bacpipe

⭐ 83 · Jupyter Notebook · Apache-2.0 · 推送 2026-11-30 · [GitHub](https://github.com/bioacoustic-ai/bacpipe) · [官网](bacpipe.siriusly.me) · 组织维护

**给生物声学研究者一键运行深度学习模型生成嵌入与预测**

bacpipe 是一个生物声学深度学习流水线：输入音频数据集，运行 20 余种预训练模型生成 embeddings 与分类器预测，并用 probing、聚类、基准测试进行评估，结果按标准化目录结构保存。内置基于 panel 的交互式仪表盘，可按模型、标注标签或聚类标签着色可视化嵌入，支持 2D/3D 展示与噪声过滤。提供三种使用方式：pip 安装、Python 源码运行，以及免安装 Python 的独立应用包（Windows/macOS/Linux，仅 CPU，约 4 GB，首次使用模型时需联网下载 checkpoint）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 20 余种生物声学模型（AudioMAE、BirdNET、Perch、BEATs、蝙蝠/鲸类/昆虫模型等）并给出采样率与嵌入维度对照表
- 嵌入生成、降维（PCA/t-SNE/UMAP）、probing 与聚类评估一体化流水线
- 内置交互式仪表盘，支持按文件元数据、annotations.csv 标注或聚类标签着色
- 提供免 Python 的独立应用包，解压即可在浏览器中配置运行

## 适用场景

- 用自己的音频数据批量生成多个模型的 embeddings 并对比
- 已有 annotations.csv 标注时做物种/叫声分类评估与基准测试
- 通过仪表盘探索录音数据的聚类结构
- 接入自定义模型与现有模型做对比评估

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L21: **bacpipe** makes using deep learning models for bioacoustics easy!
> L22: Using **bacpipe** you can generate embeddings and classifier predictions and evaluate them using probing, clusterin
> L81: **bacpipe** requires a dataset of audio files, runs them through a series of models, and generates embeddings. Thes

## 星数曲线

```mermaid
xychart-beta
    title "bioacoustic-ai/bacpipe 星数(近 7 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-19", "2026-11-28", "2026-12-04", "2026-12-05"]
    y-axis "stars" 76 --> 84
    line [78, 77, 79, 80, 81, 83, 83]
```

2026-11-02 78 → 2026-12-05 83（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `fec09b376787` · [字段定义](../../DATASET.md)*
