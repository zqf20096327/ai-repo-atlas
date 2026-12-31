# datayoga-io/tracemodel

⭐ 15 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/datayoga-io/tracemodel) · [官网](https://datayoga-io.github.io/tracemodel/) · 组织维护

**Python 财务建模库：每个数字有地址、来源与校验规则**

tracemodel 提供在 Python 中构建财务模型的库：为每个数字分配固定地址并记录来源（文档、页码等键），以声明式规则校验数值并报告违规项。支持逐步构建模型、开放维度逐条录入事实、日期/期间维度按天分摊、版本控制与逐值审核，并可通过 to_excel 输出。面向 FP&A、金融建模人员与数据质量场景；同时为 AI agent 提供固定定义供其写入数值并做一致性校验。需 Python 3.12+，Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个数值携带来源信息，支持 precedents/dependents/explain 追溯
- 声明式校验规则按标签逐项运行并报告违规与缺失组合
- 支持版本控制、分支与逐值接受/拒绝审核
- 提供 to_excel 输出与模型持久化存储

## 适用场景

- 在 Python 中搭建带来源与审计线索的财务模型
- 逐条录入发票、付款等事实数据并按月汇总校验
- 让 AI agent 按固定定义填写模型数值并接受校验
- 将模型输出为 Excel 供财务团队使用

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L9: tracemodel lets you build a financial model in Python in which every number has a fixed address,
> L10: a source you can open, and rules that check it. It also gives AI agents a fixed definition to fill: the agent
> L65: |AI agent writes values|free-form|free-form|validated against a fixed definition|

## 星数曲线

```mermaid
xychart-beta
    title "datayoga-io/tracemodel 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-30", "2026-12-31"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-12-02 14 → 2026-12-31 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `3173b83c0318` · [字段定义](../../DATASET.md)*
