# OpenByteInc/QuantDinger

⭐ 14,370 · Python · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/OpenByteInc/QuantDinger) · [官网](https://ai.quantdinger.com) · 组织维护 · 中文 README

**自托管开源量化交易平台：AI 研究、策略回测与实盘执行**

面向独立交易者、Python 策略作者和小团队的自托管量化研究平台，工作流为 AI 研究→Python 策略开发→回测→模拟→实盘。核心机制包括：Factor Lab 因子基准测试（IC 留存、BH 假发现控制）、策略参数进化（随机/网格/TPE 优化与 walk-forward 验证）、信号-only 虚拟账户、沙箱隔离执行不受信策略代码。技术栈为 Flask + PostgreSQL + Kafka + Redis + Celery，通过 Docker Compose 部署，默认栈不含监控组件。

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

- Factor Lab 支持 40 种技术/基本面/TA-Lib/Qlib 因子基准测试
- 策略进化支持 TPE 优化、walk-forward 验证与 PBO/Deflated Sharpe 评估
- 多进程架构：交易 worker、策略评估、Kafka 审计等角色分离
- Web、移动 H5、Human API、Agent Gateway 与 MCP 多端接入

## 适用场景

- 自托管管理加密交易所与券商的模拟和实盘交易
- 用 AI 辅助做基本面、财报与新闻研究后编写策略回测
- 做因子挖掘与策略参数优化的量化研究
- 搭建多租户量化服务并保留审计日志

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L213: QuantDinger is an **open-source AI Trading OS** for independent traders, Python
> L218: - multi-provider AI research, including conversational analysis, fundamentals, filings, and news;
> L223: - web, mobile H5, human API, Agent Gateway, and MCP access;

## 星数曲线

```mermaid
xychart-beta
    title "OpenByteInc/QuantDinger 星数(近 25 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 13730 --> 14411
    line [13786, 13806, 13827, 13851, 13875, 13888, 13899, 13912, 13948, 13987, 14011, 14030, 14054, 14083, 14121, 14152, 14182, 14209, 14227, 14251, 14262, 14304, 14320, 14335, 14355]
```

2026-11-15 13,786 → 2026-12-14 14,355（+569）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `1be3318f2aa2` · [字段定义](../../DATASET.md)*
