# OpenByteInc/QuantDinger

⭐ 14,481 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/OpenByteInc/QuantDinger) · [官网](https://ai.quantdinger.com) · 组织维护 · 中文 README

**自托管的 AI 量化交易研究与实盘执行平台**

QuantDinger 定位为面向独立交易者、Python 策略作者与小团队的量化研究平台，功能覆盖 AI 研究、Python 指标与 Strategy API V2 开发、因子研究、服务端回测、参数优化、模拟/实盘多资产执行、风控与审计日志。部署以 Docker Compose 为主，提供预构建镜像、源码部署与 AWS Marketplace 三条路径；支持 Web、移动 H5、Human API、Agent Gateway 与 MCP 多端接入。社区可维护指标与策略文件库；架构基于 Python 3.12、PostgreSQL、Redis、Kafka 与 Celery worker 分工。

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

- Factor Lab 支持 40 类因子并含 IC 保持、FDR 控制等检验机制
- 策略进化支持随机/网格/TPE 优化与 walk-forward 验证
- Web、移动 H5、Human API、Agent Gateway、MCP 多种接入方式
- PostgreSQL+Redis+Kafka 的容器化架构，含沙箱执行不可信策略代码

## 适用场景

- 本地部署一套私人量化研究工作流（数据、策略、回测、执行）
- 给小型交易团队搭建带风控与审计日志的模拟/实盘执行栈
- 通过 MCP 或 Agent Gateway 让 agent 调用回测与因子研究任务

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L202: QuantDinger is an **open-source AI Trading OS** for independent traders, Python
> L203: strategy authors, and small teams. Its local-first, self-hosted design keeps
> L207: - multi-provider AI research, including conversational analysis, fundamentals, filings, and news;
> L212: - web, mobile H5, human API, Agent Gateway, and MCP access;

## 星数曲线

```mermaid
xychart-beta
    title "OpenByteInc/QuantDinger 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 13788 --> 14544
    line [13851, 13875, 13888, 13899, 13912, 13948, 13987, 14011, 14030, 14054, 14083, 14121, 14152, 14182, 14209, 14227, 14251, 14262, 14304, 14320, 14335, 14355, 14370, 14401, 14430, 14481]
```

2026-11-19 13,851 → 2026-12-18 14,481（+630）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `a405419ce737` · [字段定义](../../DATASET.md)*
