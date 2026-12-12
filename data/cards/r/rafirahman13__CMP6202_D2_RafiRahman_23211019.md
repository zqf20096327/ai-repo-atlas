# rafirahman13/CMP6202_D2_RafiRahman_23211019

⭐ 3 · Jupyter Notebook · 推送 2026-12-05 · [GitHub](https://github.com/rafirahman13/CMP6202_D2_RafiRahman_23211019) · 个人维护

**课程作业级可复现 ML 流水线：预测公司破产风险**

面向贷方信用风险场景的可复现机器学习项目，在 UCI 台湾企业破产数据集（6,819 家公司、95 项财务比率、3.2% 破产率）上构建并评估破产预警模型。流水线覆盖 EDA、类别不平衡处理（SMOTE 仅在训练折内）、重复交叉验证、超参数调优与校准，最终模型为逻辑回归、extra trees 与 XGBoost 的软投票集成。通过冻结配置哈希与测试集锁控制泄漏，结果写入 report_numbers.json，仅供 CPU 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- run_all.py 分阶段流水线，每阶段缓存、中断可续跑（首次全量约 55 分钟/2 核）
- 泄漏控制：分层切分先行、折内拟合变换器、配置冻结哈希后才允许读测试集并记录访问日志
- 9 个模型族 + no-skill 基线，含 SHAP/置换重要性等解释与 25 项 pytest 测试
- 全随机种子固定（seed=42），提供可复现性校验脚本

## 适用场景

- 复现一份含泄漏控制与测试集锁的公司破产预测分析
- 学习类别不平衡、PR-AUC 与成本敏感阈值评估的完整流程
- 作为课程作业对照报告与代码的映射结构

## 场景标签

 · 领域:机器学习/金融风控

## 证据(README 行号)

> L8: Reproducible machine-learning project that builds and evaluates a bankruptcy early-warning model on the
> L21: |Primary model (frozen before testing)|Soft-voting ensemble of logistic regression, extra trees and XGBoost, Platt-

## 星数曲线

```mermaid
xychart-beta
    title "rafirahman13/CMP6202_D2_RafiRahman_23211019 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-09 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `385f1646a176` · [字段定义](../../DATASET.md)*
