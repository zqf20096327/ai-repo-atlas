# alfaro96/scikit-lr

⭐ 15 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/alfaro96/scikit-lr) · [官网](https://alfaro96.github.io/scikit-lr/) · 个人维护

**兼容 scikit-learn 的标签排序与部分标签排序 Python 库**

scikit-lr 是构建在 scikit-learn 之上的 Python 包，处理标签排序（label ranking）与带并列的部分标签排序（partial label ranking）两类学习任务：每个样本对应一组标签的排序而非单一类别，模型为新样本预测该排序。提供的估计器与评价指标遵循 scikit-learn API，可与 pipeline、交叉验证、超参数搜索等工具配合使用。要求 Python ≥3.13，通过 pip 安装，含 Cython 扩展，项目源于 2019 年的博士论文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供标签排序与部分标签排序的估计器和评价指标
- 遵循 scikit-learn API，兼容 pipelines、交叉验证与超参数搜索
- 含 Cython 扩展，发布 wheel 包
- MIT 许可证分发

## 适用场景

- 为每个样本预测一组标签的完整排序而非单分类
- 处理预测结果允许并列的部分标签排序问题
- 在 scikit-learn 工作流（pipeline、网格搜索）中使用排序学习模型

## 场景标签

 · 领域:机器学习/排序学习

## 证据(README 行号)

> L5: scikit-lr is a Python package for label ranking and partial label ranking, built on top of scikit-learn and distribu
> L7: In label ranking, each sample is associated with a ranking of a fixed set of labels instead of a single class, and t

## 星数曲线

```mermaid
xychart-beta
    title "alfaro96/scikit-lr 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-31"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-01 15 → 2026-12-31 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `2aa81b480cfe` · [字段定义](../../DATASET.md)*
