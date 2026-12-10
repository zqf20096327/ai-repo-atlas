# NLM-DIR/NSForest

⭐ 71 · HTML · MIT · 推送 2026-12-03 · [GitHub](https://github.com/NLM-DIR/NSForest) · 组织维护

**从单细胞RNA测序数据中识别细胞类型最小标记基因组合的机器学习方法**

NS-Forest 是一个 Python 实现的算法工具，用于从单细胞/单核 RNA 测序实验中为每个细胞类型簇找出必要且充分的最小标记基因组合。流程包括二值评分筛选候选基因、随机森林按 Gini 不纯度排序、决策树穷举评估并以 F-beta 分数选出 1-6 个标记基因，同时输出 precision、recall 与 On-Target Fraction 指标；另提供对任意标记基因集合的分类性能评估模块。面向生物信息学与单细胞研究者，支持 Python 3.11-3.14（Linux），通过 git clone 源码安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 随机森林+决策树两阶段筛选，每个簇输出 1-6 个最小标记基因组合
- 输出 F-beta、precision、recall 与 On-Target Fraction 分类指标
- 评估模块可用于评测任意标记基因集合的表现
- 读取 AnnData 对象（如 .h5ad 文件），兼容 scanpy 生态

## 适用场景

- 为单细胞测序数据的细胞类型簇寻找最小标记基因组合
- 评估已有标记基因集合的分类准确性
- 构建细胞类型分类模型用于后续注释

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L28: NS-Forest is an algorithm designed to identify minimum combinations of necessary and sufficient marker genes for a 
> L33: 4. Random forest: The top 15 binary score genes are used as input into a random forest classifier, which ranks the 
> L35: 6. Output: The NS-Forest algorithm outputs 1-6 marker genes per cluster along with the classification metrics (F-be

## 星数曲线

```mermaid
xychart-beta
    title "NLM-DIR/NSForest 星数(近 2 点)"
    x-axis ["2026-11-11", "2026-12-10"]
    y-axis "stars" 70 --> 72
    line [71, 71]
```

2026-11-11 71 → 2026-12-10 71（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `76e44a6ce909` · [字段定义](../../DATASET.md)*
