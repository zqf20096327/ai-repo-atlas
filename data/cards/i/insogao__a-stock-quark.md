# insogao/a-stock-quark

⭐ 12 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/insogao/a-stock-quark) · [官网](https://insogao.github.io/a-stock-quark/) · 个人维护 · 中文 README

**免费免注册的 A 股历史行情与 Level-2 高频数据集，含退市股便于回测**

2011 年至今沪深北全市场（含已退市股票）的量化数据集：1 分钟线、日线、复权因子、宽基指数及证券主表、ST/停牌/涨跌停、股本市值、申万行业等参考表，另附 2026 年 9–11 月 Level-2 十档盘口与逐笔 tick CSV（含 ETF 与可转债）。数据以 48 MB 以内的 Parquet 分片经夸克网盘离线下载，manifest.json 提供逐文件 SHA256 校验，随附 sync_datahub.py 同步脚本支持增量更新，每个交易日收盘后追加当日数据，无需注册或 API Key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 全市场含退市股完整保留，配齐上市/退市日与 ST 区间，避开幸存者偏差
- 2011 年至今完整 1 分钟线（每日 241 根），附 Level-2 十档盘口与逐笔 tick
- Parquet 按需分片下载（单文件≤48MB）并逐文件 SHA256 校验
- 参考表带公告日期字段，支持按公告时点取数避免未来函数

## 适用场景

- 下载历史分钟线与复权因子做 A 股策略回测
- 读取十档盘口与逐笔 tick 做高频数据分析
- 让本地 AI 助手按说明自动下载并每日增量同步数据

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L3: # a-stock-quark · A 股全市场免费量化数据集（历史行情 + 高频逐笔）
> L41: - **Full-market coverage (SSE / SZSE / BSE, including delisted stocks)**: Complete **1-minute OHLCV bars** (241 bar
> L5: **2011 年至今 · 沪深北全市场含退市 · 分钟级/分时 1 分钟线（241 根/日）+ 日线 + 宽基指数 · 另附 Level-2 十档盘口与逐笔 tick 高频数据（含 ETF 与可转债）· Parquet 离线下载 ·

## 星数曲线

```mermaid
xychart-beta
    title "insogao/a-stock-quark 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-24"]
    y-axis "stars" 4 --> 13
    line [5, 12]
```

2026-12-23 5 → 2026-12-24 12（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `8e9b027018fa` · [字段定义](../../DATASET.md)*
