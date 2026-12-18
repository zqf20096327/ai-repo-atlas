# paperswithbacktest/pwb-toolbox

⭐ 86 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/paperswithbacktest/pwb-toolbox) · [官网](https://paperswithbacktest.com/) · 组织维护

**给量化交易者的回测工具箱：数据集+策略示例+回测框架**

Python 包（pip 安装，Python 3.10+），为系统性交易策略开发提供数据与回测工具。数据端：通过 API key 或 Hugging Face Hub 加载债券、商品、加密货币、ETF、外汇、股指、股票等资产类别的 parquet 数据集（含 1 分钟线），带按内容哈希的多级磁盘缓存与容量上限/淘汰机制。回测端：基于 Tradewind（backtrader API）引擎的构件，附带 140+ 策略示例；执行端可连接 Interactive Brokers 与 CCXT 实时下单；性能分析模块处理权益序列。免费账号仅可加载展示策略的数据行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多资产类别数据集加载（分钟线 parquet 分片，按 start/end/columns 裁剪下载）
- 多层磁盘缓存：API 数据、预处理结果、期权链数据均按内容哈希落盘
- 金融 ML 研究模块：PSR/DSR、purged CV/CPCV、CSCV/PBO、HRP 等
- 执行模块支持 Interactive Brokers 与 CCXT（加密货币）两类券商

## 适用场景

- 加载历史行情数据开发并回测交易算法
- 用金融 ML 研究模块做策略过拟合与验证分析
- 通过 IB 服务器工具在交易日自动执行实盘策略

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L4: The `paperswithbacktest` package (import name `pwb`; formerly `pwb-toolbox`, import `pwb_toolbox`) is designed to pr
> L54: The additive research modules cover PSR/DSR, purged CV/CPCV, CSCV/PBO, event labels, fractional differentiation, se

## 星数曲线

```mermaid
xychart-beta
    title "paperswithbacktest/pwb-toolbox 星数(近 4 点)"
    x-axis ["2026-11-19", "2026-12-02", "2026-12-07", "2026-12-18"]
    y-axis "stars" 82 --> 87
    line [84, 83, 86, 86]
```

2026-11-19 84 → 2026-12-18 86（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `2ebb9fc988e1` · [字段定义](../../DATASET.md)*
