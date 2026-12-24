# davidalmeida90/glassbench

⭐ 53 · HTML · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/davidalmeida90/glassbench) · [官网](https://davidariasfinance.com/glassbench/) · 个人维护

**金融 agent 系统的统一接入与基准测试平台**

将 TradingAgents、AI Hedge Fund、Vibe-Trading 及自定义系统通过适配器接入同一平台，在同一股票与日期上运行并逐条记录 agent 的读取内容、推理流与决策，存入 SQLite 运行数据库（含模型、成本、工具调用等字段，可过滤导出 CSV）。提供每 agent 的实时/回放前端、模型与框架基准、周度网格回测（对照买入持有与随机安慰剂），并可通过 trade.py 把一次运行转为 Interactive Brokers 纸账户的 bracket 订单。声明为研究与教育工具，仅限 paper 交易。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每 agent 一张卡片的前端，展开可见每次 LLM 调用与工具调用结果，运行可逐步回放
- SQLite 运行数据库记录框架版本、模型、成本、评级等字段，附作者 117 次运行数据
- 基准测试可指定任意 provider/model id，DeepSeek 为默认，支持本地 Ollama 与 llama.cpp 模型
- trade.py 将运行结果转为 Interactive Brokers 纸账户 bracket 订单

## 适用场景

- 在同一股票和日期上对比多个金融 agent 框架的表现与成本
- 回放并审查每次 agent 运行的推理过程与工具调用
- 对金融 agent 策略做周度网格回测并对照基准规则
- 把一次分析结果落地为纸账户交易订单进行演练

## 场景标签

`LLM 可观测性` `模型评测` `金融量化` · 领域:评测与运维

## 证据(README 行号)

> L1: Glassbench: connect and benchmark finance agent systems in one platform, then trade on them. Frameworks TradingAgent
> L15: Glassbench connects finance agent systems to one platform, runs them on the same stock and date, and records what t
> L19: - **Benchmark models and frameworks.** Pick the provider and type any model id; DeepSeek is the default, and OpenAI

## 星数曲线

```mermaid
xychart-beta
    title "davidalmeida90/glassbench 星数(近 8 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-02", "2026-12-06", "2026-12-10", "2026-12-18", "2026-12-23", "2026-12-24"]
    y-axis "stars" 46 --> 55
    line [47, 48, 50, 51, 53, 54, 53, 53]
```

2026-11-25 47 → 2026-12-24 53（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `b72d3b5c462d` · [字段定义](../../DATASET.md)*
