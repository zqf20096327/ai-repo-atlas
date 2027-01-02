# MHKhan50/education-personalised-learning-agents

⭐ 9 · Python · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/MHKhan50/education-personalised-learning-agents) · 个人维护

**基于学习者答题历史做个性化练习预测的研究代码**

论文配套研究代码：在两个公开教育数据集（ASSISTments 2009-2010 与 STATICS 2011）上，比较从简单正确率统计到深度知识追踪（DKT，LSTM）的六种模型，量化预测学生答对下一题时各信息来源（题目、练习、学生自身）的贡献。提供运行脚本输出汇总 JSON，CPU 上计数模型约 2 分钟、DKT 约 40 分钟。面向知识追踪/教育数据挖掘研究者，复现论文结果。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六种模型对比：global/skill/student/PFA/PFA+student/DKT
- DKT（PyTorch，LSTM 100 隐单元）3 种子平均，报告 bootstrap AUC 区间
- 运行脚本输出 results/summary.json 与 dkt_summary.json
- 复用 DKVMN 论文发布的预处理数据划分

## 适用场景

- 在公开教育数据集上复现或扩展知识追踪实验
- 比较浅层计数模型与深度知识追踪的预测效果
- 评估加入学生画像信息对下一题答对预测的增益

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L30: |DKT|an LSTM that reads the student's whole answer history (Piech et al., 2015); 100 hidden units, windows of 200 a
> L32: ## Results
> L77: ## Run

## 星数曲线

```mermaid
xychart-beta
    title "MHKhan50/education-personalised-learning-agents 星数(近 4 点)"
    x-axis ["2026-12-26", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 5 --> 10
    line [6, 8, 9, 9]
```

2026-12-26 6 → 2027-01-02 9（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `01040a5029a3` · [字段定义](../../DATASET.md)*
