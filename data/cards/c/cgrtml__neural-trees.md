# cgrtml/neural-trees

⭐ 38 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/cgrtml/neural-trees) · [官网](https://pypi.org/project/neural-trees/) · 个人维护

**Python 软决策树与分类器统计比较库：可解释表格建模**

以 PyTorch 为后端、兼容 scikit-learn API（fit/predict/score，可入 Pipeline）的 Python 库，实现软决策树、分层专家混合、多元/全元决策树与 GAL，附带 5x2cv F 检验、McNemar、配对 t 检验等分类器比较测试及同规模可解释模型审计模块。支持 GPU（自动选 CUDA/MPS/CPU）、逐预测解释与反事实、导出为 numpy/ONNX/规则树。Torch 惰性导入，numpy 部分可在无 torch 环境运行；Iris 等小数据集上深度树弱于 CART（README 自述）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- scikit-learn 兼容 API，可在 Pipeline 中使用
- PyTorch 后端 GPU 支持，device=auto 依次选 CUDA/MPS/CPU
- explain() 给出路径、门控与验证反事实的逐预测解释
- to_numpy()/to_onnx()/to_hard_tree() 多种导出

## 适用场景

- 在表格数据上训练可读、可解释的软决策树
- 用统计假设检验比较多个分类器差异是否显著
- 把模型导出为 ONNX 或规则树用于部署或解读

## 场景标签

 · 领域:机器学习/可解释建模

## 证据(README 行号)

> L3: Soft decision trees, mixture of experts and statistical model comparison tests for Python. A scikit-learn compatible
> L19: - scikit-learn compatible API (`fit`, `predict`, `score`, works in `Pipeline`)
> L22: - Soft Decision Trees (classifier and regressor), Hierarchical Mixture of Experts, Multivariate and Omnivariate Tre

## 星数曲线

```mermaid
xychart-beta
    title "cgrtml/neural-trees 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-06", "2027-01-02"]
    y-axis "stars" 37 --> 40
    line [39, 38, 38]
```

2026-12-03 39 → 2027-01-02 38（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `49e4c9372a75` · [字段定义](../../DATASET.md)*
