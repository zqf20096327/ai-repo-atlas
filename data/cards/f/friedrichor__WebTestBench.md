# friedrichor/WebTestBench

⭐ 14 · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/friedrichor/WebTestBench) · [官网](https://friedrichor.github.io/WebTestBench/) · 个人维护

**评测 LLM agent 能否端到端做 Web 测试的基准**

WebTestBench 是一个 Web 测试评测基准：以 100 个 Web 应用、7 个领域、1,750 条验证检查（含 448 条自然产生缺陷的检查）构成数据集，每个实例打包为 Harbor 任务。评测对象为 agent 在浏览器中自主决定测试内容并检出缺陷的能力，流程分为清单编写（rubric）与浏览器中的缺陷检测两个环节。附带的排行榜给出 22 个模型各 300 次试验的覆盖率、精确率、召回率与缺陷 F1 结果。项目页与排行榜已上线，旧代码库在 v0.0 分支。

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

- 100 个 Web 应用、7 领域、1,750 条验证检查的评测数据集
- 清单编写 + 浏览器缺陷检测两环节的端到端评测流程
- 22 个模型 × 300 次试验的排行榜（Coverage/Precision/Recall/F1）
- 实例以 Harbor 任务格式打包，产出 checklist.json 与 test_results.json

## 适用场景

- 评估 agent 在 Web 应用上自主发现缺陷的能力
- 对比不同 LLM 在端到端 Web 测试任务上的表现
- 获取带金标准标注的 Web 测试检查数据用于研究

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L18: WebTestBench evaluates whether agents can decide **what to test** and **detect defects** in interactive web applica
> L60: WebTestBench spans **100 web applications** across **7 domains**. Its **1,750 verification checks** cover three dim
> L86: Each of the 100 WebTestBench instances is packaged as a Harbor task with the following structure.

## 星数曲线

```mermaid
xychart-beta
    title "friedrichor/WebTestBench 星数(近 3 点)"
    x-axis ["2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-27 13 → 2026-12-31 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `40d4764c3114` · [字段定义](../../DATASET.md)*
