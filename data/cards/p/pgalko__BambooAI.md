# pgalko/BambooAI

⭐ 859 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/pgalko/BambooAI) · [官网](bambooai.org) · 个人维护

**面向数据工作者的透明可复现 AI 数据分析工作台**

以 LLM Analyst 为核心的数据分析工作台：给定数据集与问题，模型在持久 Python 环境中探索数据、编写并执行代码、迭代形成分析。完整记录执行代码、输出、图表与模型交互，数值结论关联到产生它的代码，并在全新 Python kernel 中重放验证可复现性。Adaptive 模式引入独立 Reviewer 模型质疑假设；分析可转化为可复用例程应用新数据集。支持商业与开源权重模型（含 Ollama/vLLM 本地推理），代码在隔离容器中执行。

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

- 完整计算记录：代码、输出、图表与模型交互全程可查
- fresh kernel 重放验证数值结果的可复现性
- Adaptive 模式独立 Reviewer 模型可质疑假设并要求补测
- 支持 Ollama/vLLM 本地模型与 OpenRouter 多种预设

## 适用场景

- 上传 CSV/Parquet 等数据并用自然语言提问做分析
- 需要追溯并核验 AI 分析结论来源的场景
- 把已验证的分析流程固化为可复用例程跑新数据
- 本地模型环境下的私有数据分析

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L9: BambooAI is an AI-powered data analysis workbench designed to make the analytical process transparent, reproducible 
> L11: At its core is an LLM Analyst working in a persistent Python environment. Given a dataset and a question, the Analy
> L73: The application supports a range of commercial and open-weight models, including locally hosted models served throu

## 星数曲线

```mermaid
xychart-beta
    title "pgalko/BambooAI 星数(近 15 点)"
    x-axis ["2026-11-12", "2026-11-16", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-11"]
    y-axis "stars" 845 --> 860
    line [846, 847, 849, 848, 849, 850, 851, 853, 854, 855, 856, 857, 858, 859, 859]
```

2026-11-12 846 → 2026-12-11 859（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `7709714a34a1` · [字段定义](../../DATASET.md)*
