# OpenByteInc/QuantDinger

⭐ 14,262 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/OpenByteInc/QuantDinger) · [官网](https://ai.quantdinger.com) · 组织维护

**自托管的 AI 量化研究交易平台：从想法到回测到实盘**

面向独立交易者、Python 策略作者和小团队的开源量化平台，采用本地优先、自托管部署。流程覆盖 AI 辅助研究、Python 指标与 Strategy API V2 开发、因子实验室（含 IC 保留率与 FDR 控制）、参数寻优与 walk-forward 验证、服务端回测、模拟/实盘多资产执行，以及风控与监控。架构上以 Docker Compose 运行 Flask API、PostgreSQL、Kafka、双 Redis 和多个 Celery/交易 worker，策略沙箱以资源限制和内核隔离执行不可信代码。部署支持预构建镜像、源码与 AWS Marketplace。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 研究支持多 provider，提供对话分析、基本面、财报与新闻功能
- Factor Lab 基准最多 40 个因子，含样本外 IC 保留与 Benjamini-Hochberg FDR 控制
- 策略进化支持随机/网格/TPE 优化与 walk-forward 验证
- web、移动 H5、Human API、Agent Gateway 与 MCP 多入口访问

## 适用场景

- 把一个市场想法用 AI 研究并转成可回测的 Python 策略
- 在接入券商前用模拟盘和信号虚拟账户验证策略
- 自托管管理加密交易所与传统券商的多资产执行
- 小团队搭建带审计日志与监控的量化研究环境

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L198: QuantDinger is an **open-source AI Trading OS** for independent traders, Python
> L203: - multi-provider AI research, including conversational analysis, fundamentals, filings, and news;
> L208: - web, mobile H5, human API, Agent Gateway, and MCP access;

## 星数曲线

```mermaid
xychart-beta
    title "OpenByteInc/QuantDinger 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 13574 --> 14312
    line [13635, 13679, 13699, 13725, 13736, 13761, 13786, 13806, 13827, 13851, 13875, 13888, 13899, 13912, 13948, 13987, 14011, 14030, 14054, 14083, 14121, 14152, 14182, 14209, 14227, 14251, 14251]
```

2026-11-08 13,635 → 2026-12-08 14,251（+616）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 low · 依据 README sha `3117543b9f2e` · [字段定义](../../DATASET.md)*
