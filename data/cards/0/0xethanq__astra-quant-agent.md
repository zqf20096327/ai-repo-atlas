# 0xethanq/astra-quant-agent

⭐ 426 · Python · NOASSERTION · 推送 2026-11-27 · [GitHub](https://github.com/0xethanq/astra-quant-agent) · [官网](https://astraquant.top) · 个人维护 · 中文 README

**多 LLM 协同分析+确定性风控的加密货币自动交易系统**

以 15 分钟周期运行的加密货币交易系统：LLM 议席（宏观/趋势/微观结构/逆向）分析市场并提出订单意图，由 Python 确定性代码对杠杆、仓位与止损执行绝对否决，订单经 OKX 原生条件单（OCO）在交易所侧对冲。默认以 paper trading 模式启动，实盘执行需配置并通过只读余额快照验证的交易所凭证。仅支持 OKX 原生 API 执行，提供 Docker Compose 与裸机两种部署方式，附 Vue 3 前端工作台与管理面。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多模型议席机制：可配置 DeepSeek-V3/R1、Claude 3.5 Sonnet、GPT-4o、Qwen 等模型分别承担不同分析席位
- 确定性 Python 风控门：最大持仓、回撤熔断、杠杆钳制、R:R 下限等规则由代码强制执行
- Fail-Closed 默认：启动即 paper trading 模式，实盘执行需凭证验证
- Prompt 缓存架构：90% 以上静态前缀广播，降低 LLM API token 成本

## 适用场景

- 7x24 自动运行加密货币合约交易策略
- 用多模型共识仲裁过滤单模型分析偏差
- 在交易所侧以原生条件单管理止损与分批止盈

## 场景标签

`金融量化` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L14: AstraQuant combines large language models (macro, technical, and microstructure analysis) with deterministic Python
> L62: 1. **Hypothesis vs. Enforcement**: LLMs analyze market structure and propose order intents; deterministic Python co
> L72: 2. Multi-Model Council (LLMs)   ──> Macro, Trend, and Microstructure seats analyze & synthesize order intent

## 星数曲线

```mermaid
xychart-beta
    title "0xethanq/astra-quant-agent 星数(近 18 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-28"]
    y-axis "stars" 393 --> 429
    line [399, 401, 402, 403, 404, 407, 408, 396, 412, 415, 416, 417, 421, 422, 423, 424, 425, 426]
```

2026-10-26 399 → 2026-11-28 426（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `a221dd664899` · [字段定义](../../DATASET.md)*
