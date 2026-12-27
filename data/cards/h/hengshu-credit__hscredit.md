# hengshu-credit/hscredit

⭐ 30 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/hengshu-credit/hscredit) · [官网](https://hscredit.hengshucredit.com/) · 组织维护 · 中文 README

**面向信贷风控人员的一站式评分卡建模与策略回测工具箱**

面向信贷风控策略与建模人员的 Python 工具箱，覆盖数据接入与探索、17 种一维分箱与二维交叉分箱、9 种编码器、特征筛选、评分卡与机器学习建模（LR、XGBoost、LightGBM、CatBoost、TabPFN 等）、规则挖掘与策略置换回测，并生成四类 Excel 评审报告。各模块可在 Python 中组合调用，也可通过 Web 工作台或 8 个 Agent Skills 以自然语言调用；附单笔单批放款订单内置数据集。可选扩展按需安装，Python 3.15 下部分依赖需 C++ 构建工具与 JDK。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 17 种一维分箱方法与二维交叉分箱，自定义目标可用 OR-Tools CP-SAT 求解
- 支持评分卡、XGBoost、LightGBM、CatBoost、TabPFN 等模型及 SHAP 解释与 PMML 导出
- 四类标准 Excel 评审报告一行代码生成，支持多报告合入同一工作簿
- Web 工作台与 8 个 Agent Skills 提供自然语言调用入口

## 适用场景

- 开发评分卡并导出分值表与 PMML 部署
- 挖掘审批规则并回测新旧策略置换影响
- 快速产出三方数据分析、模型上线等 Excel 评审报告

## 场景标签

`数据分析` `金融量化` · 领域:效率与自动化

## 证据(README 行号)

> L22: **hscredit（衡枢真信）** 是面向信贷风控的开源 Python 工具箱，涵盖数据接入与探索、特征分箱与编码、变量筛选、评分卡与机器学习建模，以及规则挖掘与策略回测。工具箱支持模型调优、评估与解释，可生成风控图表和 Exc
> L31: - **多模型选型与部署。** 支持逻辑回归评分卡、随机森林、XGBoost、LightGBM、CatBoost 及 TabPFN 等模型。可对预处理和模型参数联合调优，用时间外样本比较区分度与校准误差，按业务成本或收益选择审批阈
> L36: - **平台与 Agent。** Web 工作台可直接划分样本、编辑规则树、比较模型、导出报告，并将模型或规则集发布为预测 API。8 个 Agent Skills 将分箱、筛选、建模、回测、绘图和报告封装为可通过自然语言调用的操

## 星数曲线

```mermaid
xychart-beta
    title "hengshu-credit/hscredit 星数(近 7 点)"
    x-axis ["2026-11-28", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-24", "2026-12-27"]
    y-axis "stars" 23 --> 31
    line [24, 25, 26, 27, 28, 29, 30]
```

2026-11-28 24 → 2026-12-27 30（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `eda457944dca` · [字段定义](../../DATASET.md)*
