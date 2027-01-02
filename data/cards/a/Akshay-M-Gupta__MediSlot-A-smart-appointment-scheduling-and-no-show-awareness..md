# Akshay-M-Gupta/MediSlot-A-smart-appointment-scheduling-and-no-show-awareness.

⭐ 3 · Python · 推送 2026-12-29 · [GitHub](https://github.com/Akshay-M-Gupta/MediSlot-A-smart-appointment-scheduling-and-no-show-awareness.) · [官网](https://medislot-akshay.onrender.com/) · 个人维护

**医疗预约管理与爽约风险预测的研究型 Flask 平台**

基于 Flask + SQLite + scikit-learn 的全栈预约管理系统，覆盖患者、医生、管理员三种角色的预约生命周期，含防双重预约的事务约束、候补自动通知、PDF/CSV 报告导出与免注册演示模式。核心 ML 部分用来自巴西 Vitória 公开数据集清洗出的 2,000 条记录训练随机森林模型，输出爽约风险百分比与可解释因素，并提供模型评估指标与文档化 REST API。README 明确声明未经临床验证，仅供排班研究演示。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 随机森林爽约风险预测（Test ROC-AUC 0.723）并输出可解释因素
- 患者/医生/管理员三角色完整预约流程，含双重预约事务防护
- 免注册 Live Demo 模式：隔离会话、2 小时过期、一键重置
- 文档化 REST API 与数据集浏览器、方法论页面

## 适用场景

- 演示如何把公开医疗数据集训练的爽约预测模型接入预约系统
- 作为预约排班系统的学习/研究参考实现
- 查看模型评估、数据泄漏防护等技术文档

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L9: MediSlot transforms appointment scheduling research into a full-stack Flask + SQLite + scikit-learn web platform tha
> L11: 2. Estimates appointment no-show risk using a model trained on **2,000 curated, patient-unique records** from the p

## 星数曲线

```mermaid
xychart-beta
    title "Akshay-M-Gupta/MediSlot-A-smart-appointment-scheduling-and-no-show-awareness. 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `234632909ff3` · [字段定义](../../DATASET.md)*
