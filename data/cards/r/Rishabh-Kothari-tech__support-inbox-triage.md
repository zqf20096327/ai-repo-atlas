# Rishabh-Kothari-tech/support-inbox-triage

⭐ 3 · Python · 推送 2026-12-12 · [GitHub](https://github.com/Rishabh-Kothari-tech/support-inbox-triage) · 组织维护

**数字银行支持工单自动分诊教学项目：7 队列分类或转人工**

印度数字银行支持收件箱的自动分诊课程项目（IIT Gandhinagar PG Diploma 教学，客户与数据为虚构）：每条消息被路由到 7 个队列之一或转人工，按欺诈漏放、越界自动路由、误路由率、自动路由比例与每千条成本五项条款评分。比较关键词路由基线、TF-IDF+逻辑回归与 PyTorch 模型三种系统；验证集上神经模型较优，但在新措辞的 field sample A 上退化，当前推荐基线（DEC-005/007）。含冻结测试、泄漏检查、决策记录与团队分工。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 三系统对比：关键词路由 vs TF-IDF+逻辑回归 vs PyTorch 模型
- 按银行成本与安全五条款评分（client/accept.py score/test）
- field sample A/B 泛化评估与训练/测试泄漏审计
- 验证损失早停规则（patience 3，best epoch 10）

## 适用场景

- 学习按业务成本条款评估文本分类系统
- 复现支持工单意图分类与越界检测流程
- 对比经典基线与神经模型在新措辞数据上的表现

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L1: # <Product name>: support inbox triage for an Indian digital bank
> L5: Build 3, Cohort 2, IIT Gandhinagar PG Diploma in AI-ML and Agentic AI Engineering. The client and every business fig
> L14: |TF-IDF plus logistic regression|0.70|0|3|0.8%|72.5%|Rs 3,521|Pass|

## 星数曲线

```mermaid
xychart-beta
    title "Rishabh-Kothari-tech/support-inbox-triage 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `d16fe0860134` · [字段定义](../../DATASET.md)*
