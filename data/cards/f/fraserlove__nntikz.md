# fraserlove/nntikz

⭐ 106 · TeX · MIT · 推送 2026-12-13 · [GitHub](https://github.com/fraserlove/nntikz) · 个人维护

**面向学术用途的神经网络/深度学习 TikZ 图表集**

收集神经网络与深度学习概念的 TikZ 图表，定位为学术论文、讲义、学位论文与演示中使用的插图素材库。每张图为独立的 standalone LaTeX 文档，按主题分类存放于 tikz/ 目录，并提供预构建 PDF 与 PNG 预览。提供三种使用方式：直接嵌入预构建 PDF、以 standalone 包编译 TikZ 源码、或将 tikzpicture 代码段复制进文档。构建依赖 TeX 发行版与 Poppler 的 pdftoppm，Makefile 支持全量、单图构建与一致性检查，并声明构建可复现（字节级一致）。附贡献流程与统一风格指南。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖神经元、RNN/LSTM/GRU、Transformer/注意力、自编码器/GAN/VAE、计算图等类别的图表集
- 每图为自包含 standalone LaTeX 文档，可直接复制 tikzpicture 到文档
- 提供预构建 PDF 与 PNG 预览，Makefile 支持全量/单图构建与 make check 校验
- 声明构建可复现：同一图重建得到字节级一致的 PDF

## 适用场景

- 为深度学习论文或学位论文插入统一的神经网络示意图
- 按课程需要定制编译讲义中的模型结构图
- 以黑白打印友好的单色图表用于演示材料

## 场景标签

 · 领域:学术资源/图表素材库

## 证据(README 行号)

> L3: A collection of TikZ diagrams for neural network and deep learning concepts. NNTikZ is designed to provide clean and
> L55: ## Usage
> L81: Building requires a TeX distribution with TikZ, `pgfplots` and `standalone` (e.g. TeX Live), and `pdftoppm` from Po

## 星数曲线

```mermaid
xychart-beta
    title "fraserlove/nntikz 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-12-03", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 100 --> 107
    line [101, 102, 103, 104, 105, 106, 106]
```

2026-11-25 101 → 2026-12-24 106（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `c1997cdfc197` · [字段定义](../../DATASET.md)*
