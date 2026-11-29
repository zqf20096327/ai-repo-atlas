# pgalko/BambooAI

⭐ 853 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/pgalko/BambooAI) · [官网](bambooai.org) · 个人维护

**给数据分析者的可审计 AI 分析工作台：结果可检查、可复现**

一个 AI 数据分析工作台：LLM Analyst 在持久 Python 环境中探索数据集、编写并执行代码、迭代形成分析结论。系统保存完整计算记录（代码、输出、图表、中间结果、模型交互），数值结论关联到生成代码，分析结束后在新 kernel 中重放以验证可复现性；Adaptive 模式引入独立 Reviewer 模型审视证据。支持商业与开源权重模型（含 Ollama/vLLM 本地推理），Python 执行默认在隔离 Docker 容器中运行。起源于运动科学与生理数据分析，亦支持通用表格数据。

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

- 保存完整计算记录并生成 code trace，分析在新 kernel 中重放验证数值可复现
- Adaptive 模式的独立 Reviewer 模型可质疑假设、要求补充检验
- 支持商业与开源权重模型，含 Ollama/vLLM 本地推理
- 完成的可复用为 routine，无需再次 LLM 驱动即可用于新数据集

## 适用场景

- 对 CSV/Parquet/JSON/XLSX 数据提问并获得可溯源的分析报告
- 需要核验 AI 分析结论数值是否可复现的场景
- 运动科学与生理学等重复测量数据的统计分析
- 无网络环境下用本地模型做数据分析

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L9: BambooAI is an AI-powered data analysis workbench designed to make the analytical process transparent, reproducible 
> L11: At its core is an LLM Analyst working in a persistent Python environment. Given a dataset and a question, the Analy
> L69: The application supports a range of commercial and open-weight models, including locally hosted models served throu

## 星数曲线

```mermaid
xychart-beta
    title "pgalko/BambooAI 星数(近 18 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-16", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29"]
    y-axis "stars" 819 --> 856
    line [825, 826, 828, 831, 834, 836, 822, 842, 844, 845, 846, 847, 849, 848, 849, 850, 851, 853]
```

2026-10-27 825 → 2026-11-29 853（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `780943e40fbe` · [字段定义](../../DATASET.md)*
