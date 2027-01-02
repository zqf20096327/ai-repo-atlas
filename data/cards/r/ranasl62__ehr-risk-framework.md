# ranasl62/ehr-risk-framework

⭐ 25 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/ranasl62/ehr-risk-framework) · [官网](https://ehr.larucare.com/) · 个人维护

**面向学生与实验室的 EHR 风险预测防泄漏建模工作台**

面向研究与教学的纵向电子健康记录（EHR）风险建模工作台：提供时间切分、泄漏审计、Brier/ECE 校准、SHAP 解释与多模型基准（logreg/随机森林/XGBoost），经 FastAPI + Angular 界面和 `ehr-ai` CLI 交付，支持 BYO CSV 导入、可选 OMOP/FHIR 适配器及 Docker 部署。默认演示覆盖慢性病类预测任务；声明仅供研究与教育，输出非临床建议，不用于患者护理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 泄漏审计与时间切分的可复现建模流程（ingest→train→audit→calibrate→explain→serve）
- Brier/ECE 校准与 SHAP 解释在 API 与 UI 中提供
- 多模型基准 CLI（ehr-ai benchmark）输出排行榜、图表与结果 ZIP
- Docker Hub 提供已发布镜像，Angular 工作台 + FastAPI 服务

## 适用场景

- 在课程与实验室中演示数据泄漏对临床风险模型评估的影响
- 对纵向 EHR 风格 CSV 做带校准与解释的风险建模
- 用可复现基准流程对比多个临床 ML 模型

## 场景标签

`模型评测` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L10: **An open-source framework for leakage-safe, calibrated, and explainable EHR risk prediction.**
> L12: Leakage-aware **clinical machine learning** workbench for research and education: temporal splits, leakage audits, 
> L137: - Train logistic regression, random forest, or XGBoost on longitudinal or tabular demo data

## 星数曲线

```mermaid
xychart-beta
    title "ranasl62/ehr-risk-framework 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-12-03 25 → 2027-01-02 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `b8cddec14a78` · [字段定义](../../DATASET.md)*
