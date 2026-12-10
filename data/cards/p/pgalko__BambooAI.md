# pgalko/BambooAI

⭐ 859 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/pgalko/BambooAI) · [官网](bambooai.org) · 个人维护

**面向数据分析者的透明可复现 AI 分析工作台**

以持久 Python 内核中的 LLM Analyst 为核心的数据分析工作台：给定数据集与问题后探索数据、编写并执行代码、迭代推进分析。完整记录计算过程（代码、输出、图表、中间结果、模型交互），数值结论与产生它的代码关联，分析结束后在全新内核重放以验证可复现性。Adaptive 模式引入独立 Reviewer 模型审查证据，支持 Quick/Deep/Adaptive 三档预算控制，分析可转为可复用例程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 完整保留计算记录，数值结果可在全新内核中重放验证
- Adaptive 模式的独立 Reviewer 模型审查假设与证据
- 支持商业与开放权重模型，含 Ollama/vLLM 本地推理
- 完成的可分析转为可复用例程，应用到新数据集

## 适用场景

- 对表格数据提问并获得可追溯来源的分析报告
- 需要核验 AI 结论数值是否可复现的分析工作
- 把探索性分析沉淀为例程批量应用到新数据

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L9: BambooAI is an AI-powered data analysis workbench designed to make the analytical process transparent, reproducible 
> L11: At its core is an LLM Analyst working in a persistent Python environment. Given a dataset and a question, the Analy
> L69: The application supports a range of commercial and open-weight models, including locally hosted models served throu

## 星数曲线

```mermaid
xychart-beta
    title "pgalko/BambooAI 星数(近 16 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-16", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10"]
    y-axis "stars" 844 --> 860
    line [845, 846, 847, 849, 848, 849, 850, 851, 853, 854, 855, 856, 857, 858, 859, 859]
```

2026-11-11 845 → 2026-12-10 859（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `896a9b5de5d8` · [字段定义](../../DATASET.md)*
