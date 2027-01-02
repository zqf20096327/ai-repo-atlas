# qusong0627/QuantMind

⭐ 2,155 · Python · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/qusong0627/QuantMind) · [官网](https://oss.quantmindai.cn/) · 个人维护 · 中文 README

**AI 原生量化投研与模拟交易平台，打通数据到复盘闭环**

QuantMind 是一体化开源量化研究与模拟交易平台，采用 Qlib + Pandas 双引擎回测架构。工作流覆盖数据底座（QuantDB，Parquet+DuckDB）、RD-Agent 自动因子挖掘、13 种 ML/DL 模型训练（支持本地或 AutoDL GPU 节点）、每日批量推理与 Rank IC 回填、本地 T+1 模拟撮合（还原涨跌停/停牌/整手/税费）。QuantBot 作为自然语言总入口可绑定微信/QQ/飞书/钉钉等 IM 远程触发任务，并以 MCP（AK/SK 鉴权）将能力暴露给外部 Agent。部署依赖 Docker，推荐 Ubuntu，Windows 需 WSL2；已不再支持浏览器访问，需下载桌面客户端连接服务器。仅供学习研究，不构成投资建议。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Qlib + Pandas 双引擎回测，支持费率/滑点/涨跌停模拟与收益归因
- 集成 RD-Agent (AutoAlpha 2.0) 自动因子演化，内置 13 种 ML/DL 模型
- QuantBot 绑定微信/QQ/飞书/钉钉，自然语言远程触发选股、回测、复盘
- 远程 MCP（:8010）封装训练、推理、因子挖掘、回测为标准工具

## 适用场景

- A 股多因子策略的因子挖掘、模型训练与回测研究
- 本地模拟盘验证策略并每日监控 Rank IC 与特征漂移
- 通过 IM 一句话远程触发回测并接收 PDF 研报推送
- 将量化能力以 MCP 工具接入自有 Agent 流程

## 场景标签

`金融量化` `模型训练` · 领域:学习与行业

## 证据(README 行号)

> L25: **QuantMind（量化大脑）** 是开源的一体化 AI 原生量化研究与模拟交易平台，采用 **Qlib + Pandas 双引擎**架构，并以 **QuantBot** 作为自然语言总入口，打通完整量化闭环：
> L44: |**远程 MCP (`:8010`)**|基于 Streamable HTTP 与 AK/SK 鉴权，将训练、推理、因子挖掘、回测封装为标准 MCP 工具供外部 Agent 调用|

## 星数曲线

```mermaid
xychart-beta
    title "qusong0627/QuantMind 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2147 --> 2154
    line [2148, 2153, 2153]
```

2026-12-31 2,148 → 2027-01-02 2,153（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `2daeb5572f27` · [字段定义](../../DATASET.md)*
