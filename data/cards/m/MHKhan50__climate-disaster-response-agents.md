# MHKhan50/climate-disaster-response-agents

⭐ 9 · Python · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/MHKhan50/climate-disaster-response-agents) · 个人维护

**灾害推文过滤的跨灾难泛化评测管线，供研究者复现**

基于 CrisisLexT26 数据集（27,933 条推文）的训练-评测研究代码库：用 TF-IDF 词 1-2 gram 加逻辑回归构建信息性过滤模型，在随机切分、留一事件（LOEO）、留一灾种（LOHO）和 LOEO+k 四种设定下比较 AUROC 与 macro-F1，并附主动学习的标签选择研究（五种标注策略）。输出 summary.json 与图表，CPU 约 8 分钟可复现，适合 disaster informatics 研究者评估模型在新灾难上的真实表现。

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

- 四种评测设定量化随机切分的高估（约 +0.068 AUROC）
- 五种早期标注策略对比（首 k 条/随机/不确定性/多样性）
- 配对 bootstrap 区间与按事件得分输出
- CPU 即可运行，含 pytest 测试与 GitHub Actions CI

## 适用场景

- 评估灾害推文分类器在新灾难上的泛化差距
- 研究早期标注预算下主动学习策略的收益
- 复现 CrisisLexT26 上的基线结果并扩展新模型

## 场景标签

`模型评测` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L38: One model (TF-IDF word 1-2 grams and logistic regression), four ways to test it, from optimistic to realistic:
> L109: pip install -e ".[dev]"
> L111: crisisfilter --data data --out results --figures figures          # full run with the label-selection study

## 星数曲线

```mermaid
xychart-beta
    title "MHKhan50/climate-disaster-response-agents 星数(近 4 点)"
    x-axis ["2026-12-26", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 5 --> 10
    line [6, 8, 9, 9]
```

2026-12-26 6 → 2027-01-01 9（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `20a1a6efe597` · [字段定义](../../DATASET.md)*
