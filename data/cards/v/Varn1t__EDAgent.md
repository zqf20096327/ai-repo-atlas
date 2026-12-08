# Varn1t/EDAgent

⭐ 36 · Python · NOASSERTION · 推送 2026-11-14 · [GitHub](https://github.com/Varn1t/EDAgent) · 个人维护

**面向数据分析者的多智能体自动 EDA 工具，产出报告与清洗数据**

读取 CSV/Excel 数据集后，运行由 LangGraph 编排的 11 个专用 agent 的 EDA 流水线：涵盖 schema/质量/统计/异常值检测、数据清洗、相关性分析、基线模型（scikit-learn 5 折交叉验证）、模型推荐与特征工程，最终生成 HTML 报告、Streamlit 仪表盘、清洗后数据集及可复现的清洗脚本。LLM 推理前先运行确定性 Python 计算，传入 LLM 的数据被截断以防上下文过载。默认经 Ollama 本地运行，也可通过 Claude Code 或 Anthropic API 使用 Claude；LLM 生成的清洗代码在受限独立进程中执行并附带超时与自纠错循环。安装方式为 pip 安装依赖后以 Streamlit 或 CLI 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 11-agent LangGraph 流水线，无依赖关系的 agent 并行执行
- 两段式清洗：确定性 Python 预清洗 + LLM 边缘案例处理，输出可复现清洗脚本
- 默认支持 Ollama 本地推理，无需数据离开本机
- Ask 标签页：自然语言提问，模型生成 pandas 代码在受限进程中运行

## 适用场景

- 拿到一份 CSV 后自动完成完整的探索性数据分析并生成报告
- 自动清洗脏数据（缺失值、重复行、货币符号）并下载干净数据集
- 选择预测目标列后获取基于实测分数的基线模型推荐
- 在本地用 Ollama 离线分析隐私敏感数据

## 场景标签

`多智能体` `数据分析` · 领域:Agent 开发

## 证据(README 行号)

> L9: An agentic, LLM-powered Exploratory Data Analysis pipeline built with LangGraph.
> L19: You give it a CSV or Excel dataset and pick the column you want to predict. It spins up an **11-agent LangGraph pip
> L26: - **Cross-validated baseline models** (scikit-learn) so the model recommendation rests on real scores

## 星数曲线

```mermaid
xychart-beta
    title "Varn1t/EDAgent 星数(近 6 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-19", "2026-11-27", "2026-11-28", "2026-12-08"]
    y-axis "stars" 35 --> 40
    line [38, 39, 38, 37, 36, 36]
```

2026-11-08 38 → 2026-12-08 36（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `0df951171d06` · [字段定义](../../DATASET.md)*
