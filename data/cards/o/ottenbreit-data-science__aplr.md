# ottenbreit-data-science/aplr

⭐ 28 · C++ · MIT · 推送 2026-12-31 · [GitHub](https://github.com/ottenbreit-data-science/aplr) · 个人维护

**Python 回归/分类库：构建可解释的分段线性预测模型**

APLR 是一个 Python 机器学习库，基于 Mathias von Ottenbreit 提出的自动分段线性回归方法，用于构建预测性且可解释的回归与分类模型。模型项支持分段线性项与样条项两种类型，由 term_type 参数选择；APLRTuner 默认对两种类型做调优。作者在已发表论文基础上持续更新功能。通过 pip 安装，支持 Windows、多数 Linux 发行版与 macOS。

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

- 支持回归与分类两类任务
- 提供分段线性项（aplr）与样条项（spline）两种模型项类型
- 内置 APLR 调优器，默认尝试两种项类型
- 预测更平滑且可解释

## 适用场景

- 需要可解释的回归预测模型时
- 需要可解释的分类模型时
- 在建模时对比分段线性项与样条项的效果

## 场景标签

 · 领域:机器学习/统计建模

## 证据(README 行号)

> L5: APLR allows you to build predictive and interpretable regression or classification machine learning models in Python
> L7: Models can consist of two types of terms, chosen with the `term_type` parameter:

## 星数曲线

```mermaid
xychart-beta
    title "ottenbreit-data-science/aplr 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 27 --> 29
    line [28, 28]
```

2026-12-04 28 → 2027-01-02 28（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `a9c8b4f26b7e` · [字段定义](../../DATASET.md)*
