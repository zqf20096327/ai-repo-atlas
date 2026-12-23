# RomeroYang/free-llm-api-deals

⭐ 13 · Python · CC-BY-4.0 · 推送 2026-12-22 · [GitHub](https://github.com/RomeroYang/free-llm-api-deals) · [官网](https://aiplug.work/en/deals) · 组织维护 · 中文 README

**为开发者汇总 LLM API 免费额度与折扣的数据清单**

每日更新、带来源链接的机器可读数据集，汇总各家 LLM API 提供商的免费层、试用额度、限时优惠与降价信息，以 deals.json 为主数据格式，每条记录含 source_url 与 verified_at 日期以便核验来源与新鲜度。截至数据生成日收录 62 条有效、9 条已过期条目，按到期时间排序，并标注 Coding-ready 与速率限制等字段。数据由 AI Plug（一个自托管的多提供商 LLM API 中继）发布，另有中文页面提供同一集合。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | CC-BY-4.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- deals.json 机器可读格式，可直接引用或在其上构建视图
- 每条记录带 source_url 与 verified_at 实现来源可核验
- 62 条有效/9 条过期条目，按最快到期时间排序
- 标注速率限制（RPM/RPD）与 Coding-ready 字段

## 适用场景

- 选 LLM API 时查找哪些提供商有免费层或试用额度
- 在 deals.json 上构建自己的聚合或提醒视图
- 核对某条免费额度信息的来源与验证日期

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L3: A source-linked, machine-readable collection of free tiers, trial credits, limited-time offers, and price cuts acros
> L5: The data is published by AI Plug, a self-hosted multi-provider LLM API relay. The Chinese deals page shows the same 

## 星数曲线

```mermaid
xychart-beta
    title "RomeroYang/free-llm-api-deals 星数(近 5 点)"
    x-axis ["2026-11-28", "2026-12-12", "2026-12-17", "2026-12-21", "2026-12-23"]
    y-axis "stars" 9 --> 14
    line [10, 11, 12, 13, 13]
```

2026-11-28 10 → 2026-12-23 13（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `b599a3ebfaa6` · [字段定义](../../DATASET.md)*
