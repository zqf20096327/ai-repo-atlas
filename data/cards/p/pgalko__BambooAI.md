# pgalko/BambooAI

⭐ 860 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/pgalko/BambooAI) · [官网](bambooai.org) · 个人维护

**数据分析 AI 工作台：可审查、可复现的 LLM 分析过程**

以 LLM Analyst 为核心的数据分析工作台：给定数据集与问题，模型在持久 Python 内核中探索数据、写代码并迭代执行。完整记录代码、输出、图表与模型交互，数值发现关联到产生它的代码，分析结束后在新内核中重放计算以验证可复现性。可选 Reviewer 模型按间隔审查工作，可配置模型、分析深度与预算，支持本地部署或托管服务，并通过 Ollama/vLLM 使用本地开源权重模型。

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

- 完整保留计算记录，报告中数值可追溯到生成代码
- 分析完成后在新 Python 内核重放以验证结果可复现
- Adaptive 模式由独立 Reviewer 模型定期质疑与复核
- 支持商业与开源权重模型，含 Ollama/vLLM 本地推理
- 完成的可转化为可复用例程应用于新数据集

## 适用场景

- 对 CSV/Parquet/JSON/XLSX 数据提问并跟踪 AI 分析全过程
- 需要核验 AI 分析结论能否复现的场景
- 使用本地模型做数据分析而不依赖云 API
- 把已验证的分析转成例程批量应用到新数据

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
    x-axis ["2026-11-18", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-16", "2026-12-17"]
    y-axis "stars" 846 --> 861
    line [847, 849, 848, 849, 850, 851, 853, 854, 855, 856, 857, 858, 859, 860, 860]
```

2026-11-18 847 → 2026-12-17 860（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `cb1b45b20a8c` · [字段定义](../../DATASET.md)*
