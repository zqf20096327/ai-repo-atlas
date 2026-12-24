# OpenByteInc/QuantDinger

⭐ 14,631 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/OpenByteInc/QuantDinger) · [官网](https://ai.quantdinger.com) · 组织维护 · 中文 README

**自托管量化交易 OS：AI 研究加策略回测与实盘执行**

面向独立交易者、Python 策略作者与小团队的自托管量化交易平台：提供多供应商 AI 研究（对话分析、基本面、公告与新闻）、Python 指标与 Strategy API V2 开发、因子实验（含 IC 保持与 FDR 控制）、参数优化回测（walk-forward 与盲测试集）、模拟与实盘多市场执行、信号型虚拟账户与风控审计。通过 Docker Compose 部署，后端拆分为交易、策略评估、回测等多个 worker 进程；另提供桌面启动器、移动 H5、Agent Gateway、MCP 与 CLI 接入，并给出 AWS Marketplace 部署路径。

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

- 多供应商 AI 研究：对话分析、基本面、公告与新闻
- Factor Lab 基准最多 40 个技术/基本面/TA-Lib/Qlib 因子，含 out-of-sample IC 与 Benjamini-Hochberg FDR 控制
- 策略演化支持随机/网格/TPE 优化、walk-forward 验证、PBO、Deflated Sharpe 与 Monte Carlo 压力测试
- 单后端镜像拆分为 trading-worker、strategy-evaluator、celery 等多个 Compose 进程

## 适用场景

- 自托管管理加密交易所与券商账户的模拟及实盘交易
- 用 Python 编写指标与策略并做服务端回测和参数优化
- 用 AI 代理生成基本面、公告与新闻研究内容
- 通过信号型虚拟账户在不连券商的情况下验证信号并累计权益曲线

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L202: QuantDinger is an **open-source AI Trading OS** for independent traders, Python
> L207: - multi-provider AI research, including conversational analysis, fundamentals, filings, and news;
> L211: - paper and live execution across crypto exchanges and traditional brokers;

## 星数曲线

```mermaid
xychart-beta
    title "OpenByteInc/QuantDinger 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 13880 --> 14699
    line [13948, 13987, 14011, 14030, 14054, 14083, 14121, 14152, 14182, 14209, 14227, 14251, 14262, 14304, 14320, 14335, 14355, 14370, 14401, 14430, 14481, 14505, 14541, 14569, 14599, 14611, 14631]
```

2026-11-25 13,948 → 2026-12-24 14,631（+683）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 low · 依据 README sha `fe7d9f172e63` · [字段定义](../../DATASET.md)*
