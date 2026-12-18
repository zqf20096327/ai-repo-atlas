# AI-sandbox/gnomix

⭐ 136 · Python · NOASSERTION · 推送 2026-12-11 · [GitHub](https://github.com/AI-sandbox/gnomix) · [官网](https://www.nature.com/articles/s41467-026-75391-0) · 组织维护

**基因组本地血统推断工具：推断 DNA 片段的人群来源**

Gnomix 是一个本地血统推断（local ancestry inference）的 Python 实现：对已分相（beagle/shapeit/eagle）且与参考面板位点对齐的查询数据，逐片段推断其来自各参考人群的血统，输出每个标记的血统估计（.msp）、概率估计（.fb）及可选的 SNP 级标注与 Tagore 可视化。支持两种用法：用参考 VCF 与样本映射经模拟算法训练新模型，或加载预训练模型。可自定义 base 模型与 smoother 组合（如 logistic regression + XGBoost/CRF），并提供 config.yaml 高级参数与 phasing 纠错输出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持从头训练与加载预训练模型两种推断路径
- 多种 base+smoother 组合（best/fast/large/default）适配数组与全基因组数据
- 输出血统区间估计、概率估计与混淆矩阵/准确率日志
- 支持 phasing 错误纠正并导出分相后的 VCF

## 适用场景

- 对全基因组或基因分型芯片数据做本地血统去卷积
- 为下游 GWAS/PRS/PCA/Tracts 分析准备血统标注
- 训练自定义参考人群的本地血统模型并复用于其他数据集

## 场景标签

 · 领域:基因组学/生物信息

## 证据(README 行号)

> L10: This repository includes a Python implementation of Gnomix, a fast, scalable, and accurate local ancestry method. S
> L17: In both cases the models are used to infer local ancestry on provided query data that has already been phased (usin

## 星数曲线

```mermaid
xychart-beta
    title "AI-sandbox/gnomix 星数(近 11 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18"]
    y-axis "stars" 126 --> 137
    line [127, 128, 129, 130, 131, 132, 133, 134, 135, 136, 136]
```

2026-11-19 127 → 2026-12-18 136（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `9df3b8ab8f7d` · [字段定义](../../DATASET.md)*
