# ibrahimayadi/goldenhour

⭐ 3 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/ibrahimayadi/goldenhour) · 个人维护

**英国道路碰撞致死概率预测研究原型，辅助救护车调度**

面向英国 STATS19 数据的预测研究项目：在碰撞首次上报时，用仅有的初期信息估计其致死或重伤（KSI）概率，以支持救护车调度优先级判断。模型在 2019–2022 年数据上训练、2023 年校准、2024 年一次性冻结评估；流水线由 DVC 管理，评估协议先于建模固定，结果含 bootstrap 置信区间、子组与敏感性分析。项目声明为研究原型，非运行系统，尚无 API、网站或发布版本，代码以 Python 3.12 包组织，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 基于 LightGBM 与逻辑回归的 KSI 概率预测，含概率校准（ECE/Brier）评估
- 评估协议先于建模固定，2024 测试年仅一次性评分
- DVC 管理流水线参数与阶段，结果由 metrics 文件记录并有测试核对
- 按国家、城乡、昼夜、道路使用者群体做子组与敏感性分析

## 适用场景

- 研究如何在首次上报信息受限时预测碰撞严重程度
- 复现带预注册式评估协议的风险预测实验
- 参考概率校准与规则基线对比的评估方法

## 场景标签

`MLOps` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L11: **Predicting, at the moment a road collision is first reported, the probability that it is fatal
> L14: > **Status: the work of milestone M3 (model and analysis) is done.** The model is trained and frozen, and it was
> L156: |`params.yaml`, `dvc.yaml`|Pipeline parameters and DVC stages|M0, stages from M1|

## 星数曲线

```mermaid
xychart-beta
    title "ibrahimayadi/goldenhour 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `a0ec98878052` · [字段定义](../../DATASET.md)*
