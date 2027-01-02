# farhanshn/tcga-lung-survival

⭐ 3 · Jupyter Notebook · MIT · 推送 2026-12-29 · [GitHub](https://github.com/farhanshn/tcga-lung-survival) · 个人维护

**基于 TCGA 临床数据的肺癌生存预测研究项目**

使用 TCGA LUAD 与 LUSC 临床数据（Liu et al., Cell 2018）预测肺癌患者总生存期：以诊断时可得的特征（年龄、性别、分期、亚型）训练 Cox 回归与 XGBoost (Cox) 模型，5 折交叉验证报告 C-index，并用 SHAP 解释特征贡献。数据需从 Hugging Face 下载 cdr parquet 文件，以 Jupyter Notebook 形式运行，并通过排除诊断后才采集的列防止标签泄漏。输出为风险评分而非概率或天数。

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

- Cox 回归与 XGBoost (Cox) 两种生存分析模型，5 折交叉验证 C-index 约 0.613
- SHAP 特征解释与独热编码特征可视化
- 排除诊断后采集的列以避免标签泄漏
- 移除 TCGA 撤回记录（Redaction 列过滤）

## 适用场景

- 复现肺癌生存分析建模流程
- 学习生存分析中的数据泄漏防范方法
- 用 SHAP 解释生存模型的风险因素

## 场景标签

`模型评测` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L3: Predicting overall survival of lung cancer patients (TCGA LUAD & LUSC) from clinical data, using Cox regression and 
> L6: Using information available at diagnosis (age, gender, stage, tumor type), rank patients by their risk of death. Man
> L24: pip install -r requirements.txt

## 星数曲线

```mermaid
xychart-beta
    title "farhanshn/tcga-lung-survival 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `4d23f47ee919` · [字段定义](../../DATASET.md)*
