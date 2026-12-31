# weijianzhg/edgeforager

⭐ 5 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/weijianzhg/edgeforager) · [官网](https://tunedtensor.com/edgeforager) · 个人维护

**自托管 AI 市场研究分析工具：监控预测市场与金融资产**

运行在用户自己电脑上的开源 AI 市场研究分析工具：每十分钟扫描 Polymarket、Kalshi 的价格变动与流动性，也可跟踪股票、ETF、商品与加密货币；由本地或托管模型驱动的分析师基于 OpenClaw 检阅已保存的报价与新闻，独立的验证程序核查原始数据，结果展示在本地 dashboard 并可推送 Telegram 告警。无钱包与签名密钥，不执行交易。提供 Linux/Apple silicon 安装包及源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 监控 Polymarket/Kalshi 价格变动与流动性，内置十分钟 starter watch（无需模型）
- OpenClaw 分析师 + NVIDIA OpenShell 分离采集、分析与验证，防止篡改原始证据
- 34 个公共数据源通过内置 Rust 连接器直连，无需 Python、API key 或额外包
- Telegram 告警与本地 dashboard 展示研究卡片

## 适用场景

- 监控预测市场合约的价格异动并接收告警
- 让 AI 分析师调查自定的市场问题并给出证据与可推翻条件
- 本地模型下保持研究指令不出本机

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L9: **EdgeForager is a free, open-source AI market research analyst you run on your own computer.** Choose the markets y
> L16: - **Investigate.** Ask a question such as “Did CoreWeave fall more than QQQ today?” The private analyst uses OpenCl
> L139: For research cards, scheduled scans and Telegram alerts, see the private analyst guide. OpenClaw investigates your

## 星数曲线

```mermaid
xychart-beta
    title "weijianzhg/edgeforager 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-31"]
    y-axis "stars" 2 --> 6
    line [3, 5, 5]
```

2026-12-26 3 → 2026-12-31 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `96032b042753` · [字段定义](../../DATASET.md)*
