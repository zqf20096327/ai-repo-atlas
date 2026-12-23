# rsandx/AlphaSuite

⭐ 253 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/rsandx/AlphaSuite) · [官网](https://alphasuite.aitransformer.net) · 个人维护

**给交易员/分析师的量化分析与策略回测平台**

开源量化分析平台：基于 pybroker 的模块化策略引擎，支持 walk-forward 样本外检验、贝叶斯参数优化、内嵌波动率仓位管理与止损的风控机制；内置代码/无代码市场扫描器（20+ 预建）与无代码筛选器；数据管线从 Yahoo Finance 拉取存入 PostgreSQL；LLM 生成个股基本面/技术面报告与新闻简报。面向希望构建数据驱动策略的交易员与分析师，工作流以 ML 模型输出作为信号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 pybroker 的回测引擎，含 walk-forward 分析与贝叶斯参数优化
- 内嵌基于 ATR 波动率的仓位管理与止损风控机制
- 20+ 预建扫描器与无代码筛选器，支持自定义扫描器 SDK
- LLM 生成个股分析报告与市场新闻简报，支持 Gemini/Ollama 两种后端

## 适用场景

- 构建、调参并做样本外检验交易策略
- 用无代码筛选器扫描全球市场机会
- 自动获取并存储 Yahoo Finance 行情与基本面数据
- 用 LLM 生成个股基本面/技术面分析报告

## 场景标签

`金融量化` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: AlphaSuite is an open-source quantitative analysis platform that gives you the power to build, test, and deploy prof
> L51: * **End-to-End ML-Centric Workflow**: Strategies are built around ML features, not just enhanced by them. The model
> L88: * **AI/LLM**: LangChain, Google Gemini, Ollama

## 星数曲线

```mermaid
xychart-beta
    title "rsandx/AlphaSuite 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-27", "2026-12-02", "2026-12-15", "2026-12-23"]
    y-axis "stars" 248 --> 254
    line [249, 250, 251, 252, 253, 253]
```

2026-11-24 249 → 2026-12-23 253（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `87282d0a3a43` · [字段定义](../../DATASET.md)*
