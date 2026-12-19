# rsandx/AlphaSuite

⭐ 253 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/rsandx/AlphaSuite) · [官网](https://alphasuite.aitransformer.net) · 个人维护

**为交易者/分析师提供策略回测、扫描与 AI 报告的量化平台**

开源量化分析平台：以 pybroker 为回测引擎，提供 walk-forward 分析、贝叶斯参数优化、ML 模型（如 LightGBM）集成、基于波动率的仓位与止损风控模块；另含无代码筛选器与 20+ 预置市场扫描器。数据从 Yahoo Finance（默认）或 EODHD 抓取存入 PostgreSQL。内置 LLM 驱动的个股基本面/技术面报告与新闻简报功能，LLM 提供方可选 Google Gemini 或本地 Ollama。通过 Streamlit Web UI 运行，需 Python 3.9+、PostgreSQL 及 TA-Lib C 依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- pybroker 引擎的 walk-forward 分析与贝叶斯参数优化
- ML 模型输出直接作为交易信号（ML-native 工作流）
- LLM 生成个股分析报告与新闻简报（Gemini/Ollama 可选）
- 20+ 预置扫描器与自定义扫描器 SDK

## 适用场景

- 对交易策略做样本外验证，检查过拟合
- 用基本面与技术面筛选器扫描全球市场机会
- 为个股生成 AI 基本面/技术分析报告
- 将 LightGBM 等机器学习模型接入策略信号

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L7: * **Modular Strategy Engine**: A powerful, `pybroker`-based engine for rigorous backtesting.
> L20:  * **AI-Powered Stock Reports**: Generate in-depth fundamental and technical analysis reports for any stock using L
> L88: * **AI/LLM**: LangChain, Google Gemini, Ollama

## 星数曲线

```mermaid
xychart-beta
    title "rsandx/AlphaSuite 星数(近 7 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-25", "2026-11-27", "2026-12-02", "2026-12-15", "2026-12-19"]
    y-axis "stars" 247 --> 254
    line [248, 249, 250, 251, 252, 253, 253]
```

2026-11-20 248 → 2026-12-19 253（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `5bb08bea4089` · [字段定义](../../DATASET.md)*
