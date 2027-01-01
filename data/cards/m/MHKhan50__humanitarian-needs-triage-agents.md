# MHKhan50/humanitarian-needs-triage-agents

⭐ 9 · Python · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/MHKhan50/humanitarian-needs-triage-agents) · 个人维护

**人道主义需求分诊多智能体研究原型：也门案例+合成请求模拟器**

由两部分组成的研究原型：根目录的 ReliefMesh 合成援助请求模拟器（六类智能体处理信息补全、去重标记、证据检索、可解释紧急度排序、库存约束分配提案，并由独立审计智能体要求人工批准），以及 case-studies/yemen 下的也门地区与部门级需求排序案例研究，采用透明评分策略。另含基于 Figure Eight 灾难响应消息数据集的真实数据需求分类研究（TF-IDF+逻辑回归）。所有数据与库存均为合成，非实地验证，v0.1.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 六个智能体：Intake/Deduplication/Evidence/Priority/Allocation/Equity & Safety Auditor
- 去重仅标记不删除，审计智能体要求人工批准
- 可解释的紧急度/脆弱性/完整性评分与库存约束分配提案
- 含 23,619 条灾难消息上的 35 类需求分类器实证研究

## 适用场景

- 研究多智能体分解对去重与缺字段识别的效果
- 评估需求分类器在直接求助消息上的迁移表现
- 教学演示带安全边界的救援协调流程

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L20: A multi-agent humanitarian response coordination research prototype. It processes synthetic assistance requests, ch
> L26: 4. Priority: calculates an explainable urgency/vulnerability/completeness score.
> L31: All requests, locations, people, guidance, and inventory are synthetic. No live emergency dispatch, real aid distri

## 星数曲线

```mermaid
xychart-beta
    title "MHKhan50/humanitarian-needs-triage-agents 星数(近 4 点)"
    x-axis ["2026-12-26", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 5 --> 10
    line [6, 8, 9, 9]
```

2026-12-26 6 → 2027-01-01 9（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `39e05eb6d2ac` · [字段定义](../../DATASET.md)*
