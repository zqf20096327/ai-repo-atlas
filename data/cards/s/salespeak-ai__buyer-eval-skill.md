# salespeak-ai/buyer-eval-skill

⭐ 72 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/salespeak-ai/buyer-eval-skill) · 组织维护

**面向 B2B 软件采购者的 AI 分析师技能：核验供应商声明**

以 Claude Agent Skill（SKILL.md 文件夹）形式分发的采购调研工具：输入候选供应商名单后，它检索供应商声明、区分厂商文档与独立证据（客户评价、分析师、第三方资料），对每条声明标注 Verified/Qualified/Contradicted/Unverified/Unknown 状态，输出按影响排序的待确认问题与单文件 HTML Decision Brief。提供 Quick Eval 与 Deep Eval 两种模式，后者含加权评分与自有证据录入。要求对同一品类供应商使用相同标准，并披露已知商业关系（维护方 Salespeak 自身也向厂商出售 AI 产品）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 声明-证据分级：厂商文档确认与独立证据确认区分标注
- 两种模式：Quick Eval 默认，Deep Eval 提供 1-5 加权评分与自有证据空间
- 输出单文件无依赖的 HTML Decision Brief，供未参与运行的角色阅读
- 保存购买上下文至本地 profile，不存个人姓名与文档

## 适用场景

- 采购前对 2-3 家候选 SaaS 供应商做证据核验并生成提问清单
- 把 Decision Brief 转发给 CFO/安全负责人共同决策
- 要求供应商演示被质疑的具体能力（如双向自定义对象同步）

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L7: **An AI analyst for buying B2B software.**
> L85: Buyer Eval is an Agent Skill: a folder with `SKILL.md` at its root. Install it where your client loads skills. For 

## 星数曲线

```mermaid
xychart-beta
    title "salespeak-ai/buyer-eval-skill 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-16", "2027-01-02"]
    y-axis "stars" 70 --> 73
    line [71, 72, 72]
```

2026-12-03 71 → 2027-01-02 72（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `e19a7eabf14d` · [字段定义](../../DATASET.md)*
