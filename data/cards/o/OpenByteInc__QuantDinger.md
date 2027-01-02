# OpenByteInc/QuantDinger

⭐ 14,773 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/OpenByteInc/QuantDinger) · [官网](https://ai.quantdinger.com) · 组织维护 · 中文 README

**自托管 AI 量化交易 OS：研究、回测到实盘的一体化平台**

面向独立交易者、Python 策略作者和小团队的开源自托管量化交易平台，覆盖 AI 研究分析、Python 指标与 Strategy API V2 开发、因子实验室（IC 保留、BH 多重检验校正）、参数进化优化（随机/网格/TPE）、回测与纸面/实盘多资产执行、风控与监控。架构上以 Docker Compose 编排多个后端进程，PostgreSQL 存状态、Kafka 传事件、Redis 分缓存与任务，策略沙箱以资源限制与内核隔离执行不受信代码。桌面/移动前端、AWS Marketplace 部署与多租户 SaaS 路径均可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Factor Lab 支持 40 种技术/基本面/TA-Lib/Qlib 因子基准，含 BH 假发现控制与盲样本外验证
- 策略进化支持随机/网格/TPE 优化与 walk-forward 验证、PBO、Deflated Sharpe、蒙特卡洛压力测试
- 纸面与实盘执行覆盖加密交易所与传统券商，另有信号-only 虚拟账户
- 多提供商 AI 研究、Agent Gateway、MCP 与 CLI 多入口访问

## 适用场景

- 自托管管理加密与券商账户的策略研究与实盘交易
- Python 编写并回测、优化量化策略
- 多租户 SaaS 形式向团队提供量化研究平台

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L209: QuantDinger is an **open-source AI Trading OS** for independent traders, Python
> L214: - multi-provider AI research, including conversational analysis, fundamentals, filings, and news;
> L219: - web, mobile H5, human API, Agent Gateway, and MCP access;

## 星数曲线

```mermaid
xychart-beta
    title "OpenByteInc/QuantDinger 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 14123 --> 14832
    line [14182, 14209, 14227, 14251, 14262, 14304, 14320, 14335, 14355, 14370, 14401, 14430, 14481, 14505, 14541, 14569, 14599, 14611, 14631, 14655, 14670, 14689, 14705, 14739, 14754, 14773, 14773]
```

2026-12-04 14,182 → 2027-01-02 14,773（+591）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `62bfc1c76f76` · [字段定义](../../DATASET.md)*
