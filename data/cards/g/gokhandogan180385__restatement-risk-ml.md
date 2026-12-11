# gokhandogan180385/restatement-risk-ml

⭐ 3 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/gokhandogan180385/restatement-risk-ml) · 个人维护

**从 SEC 免费数据预测财报重述风险的机器学习工具**

基于 SEC EDGAR 免费公开数据训练的可解释机器学习项目：对 2010 年以来提交 XBRL 财报的美国上市公司（7,858 家、51,898 份年报）建模，为每份新 10-K 估计两年内收到 8-K Item 4.02 不可信赖通知的概率并排序，用 SHAP 逐条解释排名理由。采用时间切分训练（2011–2019 训练，2020+ 测试），提供 predict.py 对任意 SEC 申报人打分，附 MODEL_CARD 与限制说明。面向审计师、法务会计、监管者、投资者与研究者。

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

- 梯度提升+SHAP 对每条排名给出可读解释，并支持单调性约束编码审计知识
- Point-in-time 数据管线避免前视偏差：每个数字取首次报告值
- 时间外样本 AUC 0.73，模型与全部测试得分文件（去标识）随仓库发布
- git clone + pip 安装后可用 python3 predict.py TICKER 对任意申报人打分

## 适用场景

- 审计计划与客户承接时对申报人做优先级排序
- 法务会计对数千家申报人批量筛查
- 投资者对关注名单做尽职调查核查
- 研究者使用其开放基准数据集复现研究

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L7: When a company files an **8-K Item 4.02** notice, it tells investors that its past financial statements can no longe
> L74: - **Gradient-boosted trees** (scikit-learn), explained with **SHAP**: every individual score is broken down into th
> L53: |**Auditors and audit committees**|Audit planning and client acceptance: a ranked, explained list of where to look 

## 星数曲线

```mermaid
xychart-beta
    title "gokhandogan180385/restatement-risk-ml 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `48243d5050bb` · [字段定义](../../DATASET.md)*
