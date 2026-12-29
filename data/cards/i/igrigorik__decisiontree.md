# igrigorik/decisiontree

⭐ 1,505 · Ruby · MIT · 推送 2026-12-27 · [GitHub](https://github.com/igrigorik/decisiontree) · 个人维护

**纯 Ruby 零依赖决策树学习库，支持离散与连续特征分类**

零依赖的纯 Ruby 决策树学习库，提供 ID3（熵）、C4.5（增益率）、CART（基尼）三种切分准则，支持离散、连续与混合特征（含列类型映射与 :auto 推断），带预剪枝、规则后剪枝与 Bootstrap Bagging 集成。可导出 Graphviz DOT 并通过系统 dot 渲染 PNG/SVG/PDF，模型经 Ruby Marshal 持久化。需 Ruby 3.1+，通过 Gemfile 安装，面向 Ruby 开发者做分类训练与预测。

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

- 三种可切换切分准则（熵/增益率/基尼）与正则化选项
- Ruleset 将树转为 IF-THEN 规则并在留出集上剪枝
- Bagging 基于袋外样本剪枝的 bootstrap 集成
- #to_dot 零依赖导出 DOT，#graph 渲染 PNG/SVG/PDF

## 适用场景

- 在 Ruby 项目里训练分类决策树并做预测
- 把树转换为可读的 IF-THEN 规则集
- 训练 bootstrap 集成并对袋外样本评估准确率
- 导出决策树为图形文件做可视化

## 场景标签

 · 领域:机器学习库

## 证据(README 行号)

> L3: Zero-dependency pure-Ruby decision tree learning, C4.5-style rule post-pruning, and bootstrap bagging for discrete, 
> L8: - **Selectable split criteria** — Information Gain (`:entropy`, ID3 default), Gain Ratio (`:gain_ratio`, C4.5), and 

## 星数曲线

```mermaid
xychart-beta
    title "igrigorik/decisiontree 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-29"]
    y-axis "stars" 1504 --> 1506
    line [1505, 1505]
```

2026-12-28 1,505 → 2026-12-29 1,505（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `7b4857ba112b` · [字段定义](../../DATASET.md)*
