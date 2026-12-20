# Yash-Bandal/Medicine-Recommendation-System

⭐ 21 · Jupyter Notebook · MIT · 推送 2026-12-19 · [GitHub](https://github.com/Yash-Bandal/Medicine-Recommendation-System) · [官网](https://wellnessweave.netlify.app) · 个人维护

**给用户输入症状的疾病预测与用药/饮食建议 Web 应用**

基于 Flask + React 的健康 Web 应用：用户在仪表盘输入症状，后端加载 pickle 部署的 Scikit-learn 分类模型（57 种疾病、132 种症状的多分类），预测疾病并从数据集中检索用药、饮食、注意事项与锻炼建议。README 记录了 5 个模型的评估准确率，Random Forest 与 Multinomial Naive Bayes 最高（97.3% / 97.2%）。安装需分别启动后端（pip 安装依赖）与前端（npm 安装）。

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

- 症状→疾病预测，附带用药/饮食/注意事项/锻炼建议
- 57 种疾病、132 种症状的多分类模型
- Scikit-learn 模型经 pickle 部署到 Flask 后端
- React + Vite + TailwindCSS 健康仪表盘前端

## 适用场景

- 根据症状查询可能疾病与用药参考
- 查看对应疾病的饮食与锻炼建议
- 学习多分类疾病预测模型的完整 Web 部署流程

## 场景标签

 · 领域:医疗健康/机器学习应用

## 证据(README 行号)

> L3: A machine learning powered web application that predicts diseases based on user symptoms and recommends medications,
> L21: The system uses machine learning models trained on a medical dataset containing multiple diseases and symptoms.
> L86: 5. The model predicts the most likely disease.

## 星数曲线

```mermaid
xychart-beta
    title "Yash-Bandal/Medicine-Recommendation-System 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-11-21 21 → 2026-12-20 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `01160f4033c7` · [字段定义](../../DATASET.md)*
