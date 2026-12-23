# SilvioBaratto/optimizer

⭐ 177 · Python · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/SilvioBaratto/optimizer) · 个人维护

**基于 skfolio 的投资组合优化工具集，含数据管道与模拟交易桥**

一个 uv workspace 形式的四包组合：纯 Python 的组合优化库（sklearn/skfolio 可组合原语，26 个子模块、15 个优化器构建器）、定时市场数据摄取守护进程（PostgreSQL 持久化）、共享数据库层，以及 LLM agent 桥接组件 fund——优化器计算候选组合，用户自行选择，仅记录模拟（paper）订单，不接入券商。库单独安装无需 Docker/DB；守护进程与 fund 需 Docker+PostgreSQL。声明为研究与教育软件，非投资建议。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Python 优化库含 26 个子模块、15 个优化器构建器（Mean-Risk/HRP/HERC/NCO 等）
- fund 桥接中 LLM agent 准备并描述候选组合，用户选择，仅模拟票据
- 数据摄取支持 Yahoo Finance（yfinance）与 FRED，含新闻全文下载
- 风险工具：VaR（历史/参数/Cornish-Fisher/Monte Carlo）、Kupiec/Christoffersen 回测

## 适用场景

- 在自己的代码中构建和调优组合优化管道
- 定时维护 PostgreSQL 中的市场/基本面/宏观数据
- 让 LLM agent 准备候选组合并由本人决定后记录模拟订单

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L3: > Portfolio optimization in one **uv workspace**: a composable skfolio /
> L52: |Have the optimizer compute candidate portfolios that LLM agents prepare and describe, then choose one yourself (pa
> L97: |`fund/`|`portopt-fund`|`fund`|deepagents/langgraph bridge: *the optimizer computes candidate portfolios; you choos

## 星数曲线

```mermaid
xychart-beta
    title "SilvioBaratto/optimizer 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 176 --> 178
    line [177, 177]
```

2026-11-24 177 → 2026-12-23 177（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `879509cfc770` · [字段定义](../../DATASET.md)*
