# dceoy/mt5api

⭐ 10 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/dceoy/mt5api) · [官网](https://dceoy.github.io/mt5api/) · 个人维护

**给 AI agent 提供的 MetaTrader 5 REST API 服务**

基于 FastAPI 的 HTTP 适配层，通过 REST 端点暴露 MT5 的行情数据、账户信息、交易历史、持仓状态、订单校验与终端操作，支持 JSON/Parquet 响应（内容协商）与 API-key 认证。核心客户端由 pdmt5 提供，本产品在其上增加认证与响应格式化。实盘下单默认禁用，需显式环境变量开启；服务器端必须运行于已登录 MT5 终端的 Windows 主机，HTTP 客户端可来自任意操作系统。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 REST 端点暴露 MetaTrader 5 全部 Python 函数能力（行情/账户/订单/终端）
- JSON 与 Apache Parquet 双响应格式（content negotiation）
- 多命名终端切换（X-MT5-Terminal 头）与市场簿订阅上限控制
- 实盘下单默认禁用，需 MT5API_ENABLE_ORDER_SEND 与 secret key 双重开启

## 适用场景

- 让 AI agent 通过 HTTP 读取 MT5 行情与账户数据
- 在 Windows 主机上托管后，供任意操作系统的客户端访问交易终端
- 用 Parquet 格式批量拉取 K 线/tick 数据做量化分析

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L7: mt5api exposes MT5 market data, account info, trading history, trading state,
> L20: The API server must run on Windows. pdmt5 connects through the MetaTrader 5

## 星数曲线

```mermaid
xychart-beta
    title "dceoy/mt5api 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-26"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-14 10 → 2026-12-26 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `346cca572114` · [字段定义](../../DATASET.md)*
