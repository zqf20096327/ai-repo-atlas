# qusong0627/QuantMind

⭐ 2,148 · Python · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/qusong0627/QuantMind) · [官网](https://oss.quantmindai.cn/) · 个人维护 · 中文 README

**面向量化研究者的 AI 量化投研与模拟交易平台**

一体化 AI 原生量化研究与模拟交易平台：以 Qlib 与 Pandas 双回测引擎为核心，覆盖数据底座（QuantDB/Parquet/DuckDB）、RD-Agent 自动因子挖掘、13 种 ML/DL 模型训练、每日批量推理打分与 Top-N 选股、本地 T+1 模拟撮合与风控预检。QuantBot 作为自然语言总入口，可绑定微信/QQ/飞书/钉钉远程触发任务，并通过 :8010 端口将训练、推理、回测封装为 MCP 工具供外部 Agent 调用。推荐 Ubuntu + Docker 一键部署；README 声明仅供学习研究，不构成投资建议。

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

- Qlib + Pandas 双回测引擎，支持费率/滑点/涨跌停模拟
- 集成 RD-Agent 自主因子演化与 LightGBM/XGBoost/Transformer 等 13 种模型
- QuantBot 对话入口绑定微信/QQ/飞书/钉钉远程触发选股回测
- 远程 MCP 服务（AK/SK 鉴权）将量化能力封装为标准工具

## 适用场景

- A 股多因子策略的研究、回测与归因分析
- 每日全市场截面打分与 Top-N 选股信号生成
- 本地模拟交易复盘并监控 Rank IC、SHAP 与 PSI 漂移
- 通过 IM 远程下达量化指令并接收 PDF 研报推送

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L25: **QuantMind（量化大脑）** 是开源的一体化 AI 原生量化研究与模拟交易平台，采用 **Qlib + Pandas 双引擎**架构，并以 **QuantBot** 作为自然语言总入口，打通完整量化闭环：
> L28: 数据底座 -> 因子挖掘 -> 模型训练 -> 批量推理 -> 双引擎回测（Qlib / Pandas） -> 模拟交易 -> 监控复盘
> L46: |**因子挖掘与 13 种模型**|集成 **RD-Agent (AutoAlpha 2.0)** 自主因子演化；内置 LightGBM / XGBoost / CatBoost / GRU / LSTM / ALSTM / Tr


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `71e7da7a9d39` · [字段定义](../../DATASET.md)*
