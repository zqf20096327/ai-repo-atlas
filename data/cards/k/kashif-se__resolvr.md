# kashif-se/resolvr

⭐ 5 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/kashif-se/resolvr) · 个人维护

**用 LLM 与网页搜索做机构/人员实体消歧去重**

resolvr 处理成批传入记录（名称+文本）：判定其是数据库已有实体还是新实体、将重复新记录互链去重，并为新实体查找官网、LinkedIn、Crunchbase 与 X 链接。流程分证据搜索（Serper）、候选召回（模糊匹配/TF-IDF/链接命中）、LLM 判决、链接富化与并查集去重五阶段。约束机制包括封闭候选选择、置信度阈值、sqlite 缓存、退避重试与熔断。批处理模式运行，数据库为内存中 CSV。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM 只能从实际给出的候选与 URL 中选择，幻觉退化为空值
- 基于 Wikidata 的 196 条记录基准上报告 96.4% 判决准确率与 $0.13 LLM 成本
- 每次调用缓存，支持 --offline 纯缓存回放，数字可逐字节复现
- 服务层支持重试、熔断、时间预算与各阶段确定性回退

## 适用场景

- CRM/新闻记录入库前判断是否已存在并查重
- 为新公司或人物补全官网与社交主页链接
- 复现或扩展基于 Wikidata 的实体消歧基准

## 场景标签

 · 领域:数据工程/实体消歧

## 证据(README 行号)

> L5: **Entity resolution for organizations and people, with an LLM and web search.**
> L7: resolvr takes a batch of incoming records (a name and a bit of text), decides for each one whether it is
> L9: LinkedIn, Crunchbase and X pages for the new ones. Web search supplies the evidence, an LLM makes the

## 星数曲线

```mermaid
xychart-beta
    title "kashif-se/resolvr 星数(近 3 点)"
    x-axis ["2026-12-05", "2026-12-10", "2026-12-11"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-05 4 → 2026-12-11 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `f47f389ae3cd` · [字段定义](../../DATASET.md)*
