# friedrichor/WebTestBench

⭐ 13 · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/friedrichor/WebTestBench) · [官网](https://friedrichor.github.io/WebTestBench/) · 个人维护

**评估 LLM agent 能否完成端到端 Web 测试的基准**

WebTestBench 是一个评测基准：考察 agent 能否决定测什么并检出 Web 应用缺陷。任务流程为读取开发需求与源码、探索网站、编写检查清单（Rubric Writing），再在浏览器中执行检查并记录步骤、观察与 Pass/Fail 判定（Defect Detection）。数据集含 100 个应用、7 个领域、1,750 条验证检查，分 Completeness/Correctness/Constraint 三维度，其中 448 条对应开发中自然出现的缺陷。README 提供 22 个模型 × 每模型 300 次试验的评测结果表与排行榜、项目页链接，引用信息尚未发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 100 个 Web 应用、7 个领域、1,750 条验证检查的数据集
- Rubric 生成 + 浏览器内缺陷检测的两阶段评测流程
- 提供 22 个模型的评测结果表与在线排行榜

## 适用场景

- 评测 agent 在真实 Web 应用上的测试与缺陷检出能力
- 对比不同 LLM 在 Web 测试任务上的覆盖与 F1 表现
- 研究 Rubric 自动生成与验证检查设计

## 场景标签

`模型评测` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L18: WebTestBench evaluates whether agents can decide **what to test** and **detect defects** in interactive web applica
> L20:  An agent reads the development request and source code, explores the website, writes checks, and verifies them in 
> L60: WebTestBench spans **100 web applications** across **7 domains**. Its **1,750 verification checks** cover three dim

## 星数曲线

```mermaid
xychart-beta
    title "friedrichor/WebTestBench 星数(近 2 点)"
    x-axis ["2026-12-27", "2026-12-29"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-27 13 → 2026-12-29 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `19967671672e` · [字段定义](../../DATASET.md)*
