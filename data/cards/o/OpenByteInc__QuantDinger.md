# OpenByteInc/QuantDinger

⭐ 14,401 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/OpenByteInc/QuantDinger) · [官网](https://ai.quantdinger.com) · 组织维护 · 中文 README

**面向独立交易者的自托管 AI 量化研究交易操作系统**

QuantDinger 定位为开源 AI 量化研究平台，目标用户为独立交易者、Python 策略作者与小团队。工作流覆盖 AI 研究、Python 指标与策略开发、因子研究、回测、优化、模拟/实盘多资产执行、风控与监控。采用本地优先自托管设计，市场数据、策略代码、券商凭据由运营者掌控。架构为 Python 3.12 + PostgreSQL + Redis + Kafka + Docker Compose 的多进程后端（交易 worker、策略评估、Celery 任务等），支持 Web、移动 H5、API、Agent Gateway 与 MCP 接入，并提供多租户 SaaS 部署路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Factor Lab 支持最多 40 个技术/基本面/TA-Lib/Qlib 因子基准，含 BH 多重检验校正与样本外 IC 保留
- 策略进化搜索支持随机/网格/TPE 优化，含 walk-forward 验证、PBO 与 Deflated Sharpe 评估
- 信号-only 虚拟账户将信号转为内部虚拟订单，不连接券商、不提交实盘单
- Docker Compose 多进程架构：交易、策略评估、回测、审计、调度 worker 各自独立

## 适用场景

- 在本地自托管环境完成从因子研究到回测再到模拟盘的量化流程
- 通过 MCP 或 API 让 agent 调用研究、回测与执行能力
- 用信号-only 虚拟账户在不动真实资金的情况下跟踪策略表现

## 场景标签

`金融量化` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L197: QuantDinger is an **open-source AI Trading OS** for independent traders, Python
> L202: - multi-provider AI research, including conversational analysis, fundamentals, filings, and news;
> L207: - web, mobile H5, human API, Agent Gateway, and MCP access;

## 星数曲线

```mermaid
xychart-beta
    title "OpenByteInc/QuantDinger 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 13747 --> 14460
    line [13806, 13827, 13851, 13875, 13888, 13899, 13912, 13948, 13987, 14011, 14030, 14054, 14083, 14121, 14152, 14182, 14209, 14227, 14251, 14262, 14304, 14320, 14335, 14355, 14370, 14401]
```

2026-11-17 13,806 → 2026-12-16 14,401（+595）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 low · 依据 README sha `fcfd24b48278` · [字段定义](../../DATASET.md)*
