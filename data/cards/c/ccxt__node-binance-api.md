# ccxt/node-binance-api

⭐ 1,668 · TypeScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/ccxt/node-binance-api) · 组织维护

**Node.js 开发者的 Binance 交易所 API 异步封装库**

面向 Node.js 开发者的 Binance API 异步封装 SDK，支持 ESM 与 CJS，TypeScript 类型化。功能覆盖现货、杠杆、合约与交割 API，提供 K 线、深度等行情获取，限价/市价/止损/冰山等下单操作，以及自动重连的 WebSocket 行情流。代理支持 httpsProxy、proxyUrl、socksProxy 三种方式；可覆盖主机名（.us、.jp 等），并可调用库未直接封装的任意端点。Testnet 支持已标记 deprecated。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖现货/杠杆/合约/交割 API 与 WebSocket 流，支持 demo trading
- WebSocket 自动重连、自动时间戳生成与 RecvWindow 处理
- 支持 httpsProxy/proxyUrl/socksProxy 三类代理与可覆盖主机名
- 支持 RSA/ECDSA 签名，可调用任意未封装端点

## 适用场景

- 为自己的交易机器人封装 Binance 行情与下单逻辑
- 订阅期货 miniTicker/bookTicker/强平流等实时行情
- 批量下载期货历史数据并处理 K 线缓存

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L5: This project is designed to help you make your own projects that interact with the Binance API. You can stream candl
> L35: Actively maintained, typed, and safe SDK for the Binance REST APIs and Websockets. Supports ESM and CJS out of the 

## 星数曲线

```mermaid
xychart-beta
    title "ccxt/node-binance-api 星数(近 5 点)"
    x-axis ["2026-12-13", "2026-12-18", "2026-12-26", "2026-12-30", "2027-01-01"]
    y-axis "stars" 1667 --> 1672
    line [1671, 1670, 1669, 1668, 1668]
```

2026-12-13 1,671 → 2027-01-01 1,668（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `a346066a88e2` · [字段定义](../../DATASET.md)*
