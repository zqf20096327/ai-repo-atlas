# OpenByteInc/QuantDinger

⭐ 14,304 · Python · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/OpenByteInc/QuantDinger) · [官网](https://ai.quantdinger.com) · 组织维护 · 中文 README

**自托管的 AI 量化交易平台：从研究到回测到实盘**

QuantDinger 是面向独立交易者、Python 策略作者和小团队的本地优先量化平台：提供多供应商 AI 研究（对话分析、基本面、财报、新闻）、Python 指标与 Strategy API V2、Factor Lab 因子研究、策略参数进化优化（随机/网格/TPE）、服务端回测，以及加密交易所与传统券商的模拟与实盘执行。架构上以 Docker Compose 分离 HTTP、交易、策略评估与作业进程，使用 PostgreSQL、Kafka、Redis，并支持 Web、移动 H5、Human API、Agent Gateway 与 MCP 接入。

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

- Factor Lab 支持 40 种因子注册基准与 BH 假发现控制
- 策略进化支持 walk-forward 验证、PBO 与 Deflated Sharpe
- 沙箱子进程以资源限制与 Linux 内核隔离执行不可信指标代码
- 支持 Web、移动 H5、Human API、Agent Gateway 与 MCP 多端接入

## 适用场景

- 把交易想法写成 Python 策略并完成回测与模拟盘验证
- 在本地自托管环境中管理行情数据与券商凭证
- 用因子研究工作流筛选技术面/基本面因子
- 接入 MCP 或 API 让外部 agent 调用研究与交易能力

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L206: QuantDinger is an **open-source AI Trading OS** for independent traders, Python
> L211: - multi-provider AI research, including conversational analysis, fundamentals, filings, and news;
> L215: - paper and live execution across crypto exchanges and traditional brokers;

## 星数曲线

```mermaid
xychart-beta
    title "OpenByteInc/QuantDinger 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 13668 --> 14361
    line [13725, 13736, 13761, 13786, 13806, 13827, 13851, 13875, 13888, 13899, 13912, 13948, 13987, 14011, 14030, 14054, 14083, 14121, 14152, 14182, 14209, 14227, 14251, 14262, 14304, 14304]
```

2026-11-12 13,725 → 2026-12-11 14,304（+579）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 low · 依据 README sha `cf7d6b6906cf` · [字段定义](../../DATASET.md)*
