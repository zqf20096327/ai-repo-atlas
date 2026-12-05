# paperswithbacktest/pwb-toolbox

⭐ 83 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/paperswithbacktest/pwb-toolbox) · [官网](https://paperswithbacktest.com/) · 组织维护

**为量化交易者提供数据集与回测工具的 Python 包**

pwb-toolbox 提供系统性交易策略开发的工具与资源：通过 API key 或 Hugging Face Hub 加载多资产类别（股票、债券、加密货币、外汇等）的历史数据集，含分钟级行情分片与本地多级缓存机制；提供基于 Backtrader（或可选 Tradewind 引擎）的回测模块、实时执行模块（对接 Interactive Brokers 与 CCXT 经纪商）、绩效分析模块，以及 Ubuntu 服务器上的 IB 自动交易部署脚本。安装要求 Python 3.10+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多资产数据集加载（股票/债券/商品/加密货币/外汇/指数）与分层本地缓存
- 内置 Backtrader 或可选 Tradewind 引擎的回测构建模块
- 实时执行对接 Interactive Brokers 与 CCXT（加密货币）
- 提供 140+ 策略示例入口与 IB 服务器自动化部署脚本

## 适用场景

- 下载并缓存多资产历史行情数据用于策略回测
- 在 Backtrader 上构建和模拟交易策略
- 通过 Interactive Brokers 或 CCXT 将策略接入实时交易
- 在 Ubuntu 服务器上定时运行量化策略并监控日志

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L4: The `pwb-toolbox` package is designed to provide tools and resources for systematic trading strategies. It includes 
> L44: The `pwb_toolbox.datasets` module offers to load datasets for different asset classes, such as bonds, commodities, 

## 星数曲线

```mermaid
xychart-beta
    title "paperswithbacktest/pwb-toolbox 星数(近 6 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-10", "2026-11-12", "2026-12-02", "2026-12-05"]
    y-axis "stars" 81 --> 85
    line [83, 82, 83, 84, 83, 83]
```

2026-11-02 83 → 2026-12-05 83（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `60fab06d88a4` · [字段定义](../../DATASET.md)*
