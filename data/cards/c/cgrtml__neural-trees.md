# cgrtml/neural-trees

⭐ 38 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/cgrtml/neural-trees) · [官网](https://pypi.org/project/neural-trees/) · 个人维护

**给 sklearn 用户提供 PyTorch 实现的软决策树与 HMoE 库**

scikit-learn 兼容的 Python 库，用 PyTorch 实现软决策树（分类/回归）、层级混合专家、多变量与全变量决策树和 GAL 网络，接口含 fit/predict/score 并可嵌入 Pipeline。支持逐预测解释（路径、门控与反事实）、导出为 numpy JSON、ONNX 或可读规则树，内置 5×2cv F 检验、McNemar、配对 t 检验与等规模模型审计模块。Torch 延迟导入，无 torch 环境下 numpy 部分仍可用。附 Streamlit 交互演示与可复现基准脚本。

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

- 软决策树、HMoE、Multivariate/Omnivariate 树、GAL 的 sklearn 兼容实现
- explain() 给出预测路径、门控与已验证的反事实解释
- 导出 to_numpy()/to_onnx()/to_hard_tree() 三种形式
- 5×2cv F 检验等分类器比较检验与 equal-size 审计模块

## 适用场景

- 在 sklearn Pipeline 中训练可解释的软决策树模型
- 用统计检验比较多个分类器而非单看准确率
- 将模型导出为 ONNX 或规则树用于部署与阅读
- 通过浏览器演示上传 CSV 试跑自己的表格数据

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: Soft decision trees, mixture of experts, and statistical model comparison tests for Python. A scikit-learn compatibl
> L19: - scikit-learn compatible API (`fit`, `predict`, `score`, works in `Pipeline`)

## 星数曲线

```mermaid
xychart-beta
    title "cgrtml/neural-trees 星数(近 4 点)"
    x-axis ["2026-11-11", "2026-11-30", "2026-12-06", "2026-12-10"]
    y-axis "stars" 37 --> 40
    line [38, 39, 38, 38]
```

2026-11-11 38 → 2026-12-10 38（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `97f59850dccb` · [字段定义](../../DATASET.md)*
