# ranasl62/ehr-risk-framework

⭐ 25 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/ranasl62/ehr-risk-framework) · [官网](https://ehr.larucare.com/) · 个人维护

**面向科研与教学的 EHR 风险建模工作台：防泄漏、校准、可解释**

临床机器学习研究工作台，围绕纵向 EHR 风格数据的二分类预测任务组织流程：摄取→训练→泄漏审计→校准（Brier/ECE）→SHAP 解释→FastAPI 服务，附带 Angular 工作台界面、任务 YAML 预设、基准评测与结果 ZIP 导出。支持 CSV 导入、可选 SQL/OMOP·FHIR 适配器，提供 Docker 镜像与 Docker Hub 发布。明确限定研究与教学用途，输出不构成临床建议、不用于患者护理。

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

- 时序切分与索引时间截断的泄漏审计机制
- Isotonic 校准与 Brier/ECE 指标报告
- SHAP 解释在 API 与 UI 中均可查看
- skops 工件完整性与网络韧性压力测试

## 适用场景

- 课程中演示数据泄漏对临床模型评估的影响
- 实验室构建可复现的纵向 EHR 风险预测流程
- 对纵向/表格数据做多模型基准比较与校准分析

## 场景标签

`模型评测` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L10: **An open-source framework for leakage-safe, calibrated, explainable, and cyber-resilient EHR / CVD risk prediction
> L12: Leakage-aware **clinical machine learning** workbench for research and education: temporal splits, leakage audits, 
> L16: > **For research and education only.** Outputs are not clinical recommendations and are not intended for patient ca

## 星数曲线

```mermaid
xychart-beta
    title "ranasl62/ehr-risk-framework 星数(近 3 点)"
    x-axis ["2026-11-20", "2026-11-29", "2026-12-19"]
    y-axis "stars" 23 --> 26
    line [24, 25, 25]
```

2026-11-20 24 → 2026-12-19 25（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `27e66aa67719` · [字段定义](../../DATASET.md)*
