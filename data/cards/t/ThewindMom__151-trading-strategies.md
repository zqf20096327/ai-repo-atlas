# ThewindMom/151-trading-strategies

⭐ 103 · Python · 推送 2026-10-24 · [GitHub](https://github.com/ThewindMom/151-trading-strategies) · 个人维护

**量化研究者：以 REST API 实现 68 个非期权交易策略**

基于 FastAPI 的交易策略 API 服务，将《151 Trading Strategies》一书中 68 个非期权策略实现为 REST 端点，覆盖股票、ETF、固定收益、指数、波动率、外汇、大宗商品、期货、结构化产品、可转债、加密货币与宏观共 12 个类别。安装后经 uvicorn 启动，提供 /docs 自动文档与 Python requests 调用示例。期权类策略（第 2 章等）明确排除。README 未提供数据源、回测与实盘说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 68 个非期权策略实现为 POST REST 端点，覆盖 12 个资产类别
- KNN 与 ANN/情感分析两个机器学习类策略端点
- FastAPI 自动 API 文档（/docs）
- 策略描述以 Kakushadze & Serur (2018) 论文为例源

## 适用场景

- 以 HTTP 调用方式获取特定交易策略的信号输出
- 查阅各资产类别策略端点并对照原论文理解
- 作为自建量化服务的策略端点框架

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L3: FastAPI implementation of non-options trading strategies, using 151 Trading Strategies by Zura Kakushadze and Juan A
> L41: |POST /stocks/knn|3.17 Machine Learning (KNN)|
> L145: |POST /crypto/ann|18.2 ANN (Neural Network)|

## 星数曲线

```mermaid
xychart-beta
    title "ThewindMom/151-trading-strategies 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-17", "2026-12-22", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 27 --> 108
    line [33, 34, 35, 36, 37, 48, 96, 100, 101, 102, 102]
```

2026-12-03 33 → 2027-01-02 102（+69）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `5975e41b1215` · [字段定义](../../DATASET.md)*
