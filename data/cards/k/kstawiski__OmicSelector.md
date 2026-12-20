# kstawiski/OmicSelector

⭐ 36 · R · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/kstawiski/OmicSelector) · [官网](https://kstawiski.github.io/OmicSelector/) · 组织维护

**面向生物标志物研究者的 R 包：组学特征筛选与单样本分类**

OmicSelector 是一个面向生物标志物研究者的 R 包，基于 mlr3 生态构建：在训练数据上拟合分类器、固定 cutoff 并保存评分所需常量，支持单样本逐个打分。内建嵌套交叉验证（特征选择严格在 CV 折内进行）、Nogueira 特征稳定性指数、多目标选择等机制；2.6.0 起提供 within-sample 组合评分方法、qPCR non-detect 处理、来源审计（provenance pre-flight）与外部验证切分辅助。提供 GitHub 源码安装与含 RStudio/Web 界面的 Docker 镜像，部分方法需 Python 依赖与模型权重。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 特征选择严格限定在交叉验证折内，内外层嵌套 CV 分离
- 单样本评分：5 种 within-sample 组合学方法与冻结参考去噪附加项
- 方法注册机制：fit/score 函数即可新增方法，含 CPU 计耗实测表
- 多组学数据支持：命名列表传入多个 data.frame

## 适用场景

- 从 miRNA-seq/RNA-seq 高通量数据筛选可复现的生物标志物组合
- 开发可跨机器复现评分的冻结单样本诊断分类器
- 对生物标志物 panel 做来源感知的外部验证审计

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: OmicSelector 2 is an R package for biomarker researchers. It fits a classifier
> L135: OmicSelector is an R package for biomarker discovery that enforces methodologically sound machine learning practic

## 星数曲线

```mermaid
xychart-beta
    title "kstawiski/OmicSelector 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 35 --> 37
    line [36, 36]
```

2026-11-21 36 → 2026-12-20 36（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c5405658d46b` · [字段定义](../../DATASET.md)*
