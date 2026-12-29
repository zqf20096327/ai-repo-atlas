# paperswithbacktest/pwb-toolbox

⭐ 88 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/paperswithbacktest/pwb-toolbox) · [官网](https://paperswithbacktest.com/) · 组织维护

**量化交易策略开发与回测工具箱：数据集+策略示例**

面向系统性交易策略开发的 Python 包：提供多资产类别（债券、商品、加密货币、ETF、外汇、指数、股票）数据集加载，分钟级数据按月分片下载并本地缓存；内置回测构件（默认运行于 Tradewind 引擎，兼容 backtrader API）、实验注册表（对 Sharpe 比率按试验次数做缩减）、含 PSR/DSR、purged CV/CPCV、HRP 等金融 ML 研究模块，以及连接 Interactive Brokers 与 CCXT 的实时执行助手。需 Python 3.10+，数据访问依赖 API key 或 Hugging Face 登录。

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

- 多资产数据集加载与本地缓存（分钟级 parquet 分片，按月下载）
- 140+ 策略示例与回测构件（Tradewind 引擎，backtrader API 兼容）
- 金融 ML 研究模块：PSR/DSR、purged CV/CPCV、CSCV/PBO、HRP 等
- 实验注册表记录每次回试并缩减 Sharpe 比率

## 适用场景

- 开发并回测股票、期货、外汇等资产的量化策略
- 下载与管理分钟级历史行情数据
- 对策略组合做实时交易执行（Interactive Brokers / CCXT）
- 做金融机器学习研究（交叉验证、标签、组合构建）

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L4: The `paperswithbacktest` package (import name `pwb`; formerly `pwb-toolbox`, import `pwb_toolbox`) is designed to pr
> L55: The additive research modules cover PSR/DSR, purged CV/CPCV, CSCV/PBO, event labels, fractional differentiation, se

## 星数曲线

```mermaid
xychart-beta
    title "paperswithbacktest/pwb-toolbox 星数(近 6 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-07", "2026-12-26", "2026-12-27", "2026-12-29"]
    y-axis "stars" 82 --> 89
    line [84, 83, 86, 87, 88, 88]
```

2026-11-30 84 → 2026-12-29 88（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `68bca1232fb8` · [字段定义](../../DATASET.md)*
