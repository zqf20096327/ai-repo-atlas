# buildcraft-io/support-inbox-triage

⭐ 3 · Python · 推送 2026-12-14 · [GitHub](https://github.com/buildcraft-io/support-inbox-triage) · 组织维护

**为银行支持收件箱自动分流的文本路由系统：7 个队列或转人工**

教学项目（IIT Gandhinagar 文凭课程 Build 3）：对到达数字银行支持收件箱的每条消息分类到 FRAUD/CARDS/CHARGES 等 7 个队列，低置信度或含欺诈信号时转人工。实现三种系统：关键词路由器、TF-IDF+逻辑回归基线、PyTorch 神经模型（含 out-of-scope 类），基于 Banking77 意图映射到队列。按客户成本与安全条款（欺诈漏判、误路由率、自动路由率、每千条成本）评分，最终推荐基线模型。声明客户与数据均为虚构。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- TF-IDF+逻辑回归基线在冻结测试上自动路由 71.6%、欺诈漏判 0/240
- PyTorch 模型含 out-of-scope 类与早停规则（patience 3）
- 按客户的五项成本/安全条款用统一评分器 accept.py 验收
- 两个真实措辞现场样本（含 UPI/KYC/Hinglish）评估泛化

## 适用场景

- 将客服消息自动分流到工单队列并低置信度转人工
- 以成本敏感指标对比不同文本分类方案
- 教学场景下复现完整的模型评估与决策记录流程

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: For every message that reaches the bank's support inbox, this system picks one of seven queues (FRAUD, CARDS, CHARGE
> L62: A message goes through the saved TF-IDF and logistic regression model, which gives a probability for each of the 77

## 星数曲线

```mermaid
xychart-beta
    title "buildcraft-io/support-inbox-triage 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-23"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-14 3 → 2026-12-23 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `2a9f0d84d27f` · [字段定义](../../DATASET.md)*
