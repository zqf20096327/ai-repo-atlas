# PhilanthroPy-Project/PhilanthroPy

⭐ 16 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/PhilanthroPy-Project/PhilanthroPy) · [官网](https://PhilanthroPy-Project.github.io/PhilanthroPy/) · 个人维护

**非营利/医院募捐预测的 sklearn 库：数据不出本机**

面向非营利组织、大学发展与学术医学中心募捐团队及研究者的 Python 库，直接嵌入 sklearn Pipeline。覆盖从 CRM 数据清洗、财富筛选数据插补，到主要捐赠倾向评分、流失预测、计划捐赠意向与收入预测的完整预测流程；提供 CiviCRM、Raiser's Edge、Salesforce NPSP 的导入适配、CLI 命令与 reticulate 的 R 调用路径。设计上防止时间性数据泄漏，包内强制无网络访问，无遥测。单维护者、MIT 许可，功能分层为 Tier 1/2/3， grateful-patient 与 FinancialForecastModel 尚处 Beta/实验阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

-  Leakage-safe 特征构建：KDD Cup 1998 上测得全量特征比按决策日特征虚增 walk-forward ROC-AUC +0.376
- CLI：gift export 进，评分 CSV 出，含 leadership 升级内置模型与模型-vs-规则对比 check
- 适配 CiviCRM / Raiser's Edge / NPSP 导入，正确处理 pledge 与付款不重复计数
- 无网络设计：CI 强制 socket 抛错与模块导入白名单检查，无遥测

## 适用场景

- 对捐赠人文件训练流失/主要捐赠倾向模型并与现行简单规则对比
- 把 CRM 礼品导出清洗为捐赠人级特征表
-  grateful-patient 项目从临床就诊记录构建特征
- 研究者复现数据泄漏实验（脚本与 Zenodo 归档）

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L21: PhilanthroPy is a Python library that slots directly into `sklearn.pipeline.Pipeline`. It covers the full predictiv
> L29: - **General nonprofit & university advancement teams** (no PHI in scope): CRM cleaning, RFM segmentation, wealth-sc
> L30: - **Academic medical center (AMC) foundations running grateful-patient programs** (PHI in scope, higher scrutiny): 

## 星数曲线

```mermaid
xychart-beta
    title "PhilanthroPy-Project/PhilanthroPy 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-14", "2026-12-20", "2027-01-01"]
    y-axis "stars" 12 --> 17
    line [13, 15, 16, 16]
```

2026-12-02 13 → 2027-01-01 16（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `f169149afda9` · [字段定义](../../DATASET.md)*
