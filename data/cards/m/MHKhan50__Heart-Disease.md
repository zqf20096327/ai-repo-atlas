# MHKhan50/Heart-Disease

⭐ 10 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/MHKhan50/Heart-Disease) · 个人维护

**UCI 心脏病数据集的泄漏审计与跨医院验证研究项目**

对 2022 年心脏病预测项目（V1）的重做：在 UCI 四站点心脏病数据上审计重复行导致的分数虚高，执行留一医院外推验证，比较逻辑回归、Random Forest、XGBoost、LightGBM、CatBoost、TabPFN v2 六种模型，并评估校准、SHAP 可解释性与性别/年龄子组表现。附预印论文、Hugging Face 发布的参考模型与 CSV 泄漏检查浏览器工具，实验可在 Kaggle 或本地 pip 环境运行，作者声明仅供研究、非医疗器械。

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

- 重复行泄漏审计：显示共享数据文件中 97.1% 测试行已在训练集
- 留一医院外推验证与 bootstrap 置信区间
- 六模型比较含校准指标（Brier、ECE）与逐站点重校准分析
- SHAP 分析揭示缺失值指示符可作为医院代理特征

## 适用场景

- 复现或学习表格医学数据的泄漏审计流程
- 研究模型在新医院/新站点上的外推与校准表现
- 训练前检查 CSV 数据中的重复行泄漏

## 场景标签

`模型评测` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L44: |1|Leakage audit|How much do duplicate rows inflate reported scores?|
> L46: |3|Model comparison|Logistic regression, Random Forest, XGBoost, LightGBM, CatBoost, TabPFN v2|
> L193: pip install -e ".[models,dev]"

## 星数曲线

```mermaid
xychart-beta
    title "MHKhan50/Heart-Disease 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-31 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `277d95136ef6` · [字段定义](../../DATASET.md)*
