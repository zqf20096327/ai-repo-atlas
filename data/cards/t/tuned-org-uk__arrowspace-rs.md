# tuned-org-uk/arrowspace-rs

⭐ 43 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/tuned-org-uk/arrowspace-rs) · [官网](https://tuned-org-uk.github.io/) · 组织维护

**给 AI 搜索开发者的谱系向量检索与图分析库**

以 Rust 库形式提供的向量数据库：底层是图表示加键值存储，核心机制为 λτ（lambda-tau）索引，用 Rayleigh-Laplacian 打分构建具备谱感知的检索表，支持 λ 感知相似搜索、范围查询、行级叠加与逐元素乘法等运算，并提供图特征分析、能量分布统计与 top-k 稳定性证书。面向需要处理谱特性显著数据集的开发者，提供 Rust API 与 Python 绑定，可选 filter_banks、append、feature-diffusion 等默认关闭的 feature。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- λτ 谱打分索引：Rayleigh-Laplacian 打分构建向量检索表
- λ 感知相似搜索、范围查询与 top-k 稳定性证书（cosine_margin）
- 多权重 blend sweep 融合为单次遍历，输出与单权重逐位一致
- 重计算门控（Ratio/Count/Manual）与可选持久化追加

## 适用场景

- 为高维向量构建谱感知的相似检索索引
- 在距离度量排序偏低的数据集上做补充匹配
- 对向量数据做图特征与能量分布分析
- 比较该索引与余弦相似度的检索差异

## 场景标签

`向量数据库` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L7: `arrowspace` is a database for vectors supported by a graph representation and a key-value store. The main use-cases
> L11: `ArrowSpace` is the data structure that encapsulates the use of `λτ` (lambda-tau) indexing; a novel scoring method 

## 星数曲线

```mermaid
xychart-beta
    title "tuned-org-uk/arrowspace-rs 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 42 --> 44
    line [43, 43]
```

2026-11-25 43 → 2026-12-24 43（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `fcc6c5debc06` · [字段定义](../../DATASET.md)*
