# paperswithbacktest/pwb-toolbox

⭐ 86 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/paperswithbacktest/pwb-toolbox) · [官网](https://paperswithbacktest.com/) · 组织维护

**面向量化开发者的系统化交易策略开发与回测工具箱**

paperswithbacktest（pwb）Python 包，为开发与回测交易算法提供数据与工具：按资产类别（债券/商品/加密货币/ETF/外汇/指数/股票）加载数据集，经 API key 或 Hugging Face token 获取 parquet 分片并本地缓存；含 PSR/DSR、purged CV/CPCV、HRP 等金融 ML 研究模块、基于 Tradewind/Backtrader API 的回测引擎、实验注册表（按试验次数收缩 Sharpe）、以及连接 Interactive Brokers 与 CCXT 的实时执行助手。要求 Python 3.10+，免费账户仅能读取展示策略的行。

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

- 多资产类别数据集加载与按月分片的 1 分钟数据读取（start/end/columns 边界控制）
- 金融 ML 研究模块：PSR/DSR、purged CV/CPCV、CSCV/PBO、事件标签、分数差分、HRP 等
- 本地实验注册表在计算前记录回测配置并按试验次数收缩 Sharpe 比率
- 接入 Interactive Brokers 与 CCXT 的实时执行助手及 ib_server 部署脚本

## 适用场景

- 开发并回测股票、加密货币、外汇等资产的交易策略
- 用 Kenneth French 数据库因子做金融 ML 研究
- 通过 Interactive Brokers 或 CCXT 在真实账户中执行策略
- 在多个已试策略间做多重检验校正与实验记录管理

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L4: The `paperswithbacktest` package (import name `pwb`; formerly `pwb-toolbox`, import `pwb_toolbox`) is designed to pr
> L54: The additive research modules cover PSR/DSR, purged CV/CPCV, CSCV/PBO, event labels, fractional differentiation, se

## 星数曲线

```mermaid
xychart-beta
    title "paperswithbacktest/pwb-toolbox 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-12-02", "2026-12-07", "2026-12-21"]
    y-axis "stars" 82 --> 87
    line [84, 83, 86, 86]
```

2026-11-22 84 → 2026-12-21 86（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `e1b265772377` · [字段定义](../../DATASET.md)*
