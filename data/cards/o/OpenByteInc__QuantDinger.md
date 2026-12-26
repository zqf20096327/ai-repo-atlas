# OpenByteInc/QuantDinger

⭐ 14,670 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/OpenByteInc/QuantDinger) · [官网](https://ai.quantdinger.com) · 组织维护

**自托管的 AI 量化交易平台：研究、回测到实盘执行**

面向独立交易者、Python 策略作者与小团队的开源自托管量化交易平台，流程覆盖 AI 研究分析、Python 指标与 Strategy API V2 开发、因子研究、参数优化回测、模拟与实盘多资产执行、风控与审计日志。通过 Docker Compose 部署，架构含 PostgreSQL、Redis、Kafka 及多个后端工作进程，策略沙箱以资源限制与内核隔离运行不可信代码；提供 Web、移动 H5、Human API、Agent Gateway 与 MCP 访问入口，并以 Apache 2.0 许可发布。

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

- Factor Lab 支持 40 种技术/基本面/TA-Lib/Qlib 因子基准测试，含 BH 假发现控制与 PBO、Deflated Sharpe 等统计校验
- 策略演化支持随机/网格/TPE 优化与 walk-forward 验证
- 模拟与实盘执行覆盖加密交易所与传统券商
- Web、移动 H5、Human API、Agent Gateway 与 MCP 多入口访问

## 适用场景

- 在本地自托管环境完成策略研究、回测与模拟交易
- 通过 Factor Lab 做因子挖掘与统计显著性检验
- 接入加密交易所与传统券商执行实盘策略并保留审计日志

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L211: QuantDinger is an **open-source AI Trading OS** for independent traders, Python
> L216: - multi-provider AI research, including conversational analysis, fundamentals, filings, and news;
> L221: - web, mobile H5, human API, Agent Gateway, and MCP access;

## 星数曲线

```mermaid
xychart-beta
    title "OpenByteInc/QuantDinger 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 13946 --> 14735
    line [14011, 14030, 14054, 14083, 14121, 14152, 14182, 14209, 14227, 14251, 14262, 14304, 14320, 14335, 14355, 14370, 14401, 14430, 14481, 14505, 14541, 14569, 14599, 14611, 14631, 14655, 14670]
```

2026-11-27 14,011 → 2026-12-26 14,670（+659）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `50c4bc6a6251` · [字段定义](../../DATASET.md)*
