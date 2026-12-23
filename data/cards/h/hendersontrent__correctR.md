# hendersontrent/correctR

⭐ 29 · R · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/hendersontrent/correctR) · [官网](https://hendersontrent.github.io/correctR/) · 个人维护

**R 包：为相关样本上的 ML 模型比较计算校正检验统计量**

轻量级 R 包，针对 k 折交叉验证、重复 k 折或数据重采样产生的相关性能值，实现 Nadeau 与 Bengio (2003) 提出的校正检验统计量，修正标准 t 检验低估方差、夸大 I 类错误的问题；含 Bouckaert 与 Frank (2004) 的重复 k 折形式。提供 resampled_ttest、kfold_ttest、repkfold_ttest 三个函数，返回 t 统计量与 p 值的 data.frame，支持单尾/双尾设定。当前仅支持两个模型的比较。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个函数分别对应随机子采样、k 折与重复 k 折场景
- 实现 Nadeau-Bengio (2003) 与 Bouckaert-Frank (2004) 校正
- 返回含 t 统计量与 p 值的 data.frame，支持单尾/双尾

## 适用场景

- 比较两个模型的 k 折交叉验证结果显著性
- 对重复 train-test 划分的准确率做校正 t 检验
- 评估重采样性能值时控制 I 类错误

## 场景标签

 · 领域:统计/机器学习评估

## 证据(README 行号)

> L9: *correctR* is a lightweight R package that implements corrected test statistics for comparing the performance of two
> L11: These methods give several values per model, which is useful for estimating error and generalizability, but the val
> L12: *correctR* implements corrections for this problem proposed by Nadeau and Bengio (2003), including the repeated $k$

## 星数曲线

```mermaid
xychart-beta
    title "hendersontrent/correctR 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-23"]
    y-axis "stars" 28 --> 30
    line [29, 29]
```

2026-12-16 29 → 2026-12-23 29（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `71c10c4c2bfa` · [字段定义](../../DATASET.md)*
