# OpenByteInc/QuantDinger

⭐ 14,430 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/OpenByteInc/QuantDinger) · [官网](https://ai.quantdinger.com) · 组织维护 · 中文 README

**面向独立交易者的自托管 AI 量化研究与交易平台**

QuantDinger 定位为自托管的开源量化交易系统，面向独立交易者、Python 策略作者和小团队，数据与经纪商凭证保留在运营者本地。功能链路覆盖 AI 研究（多供应商对话式分析、基本面、公告与新闻）、Python 指标与 Strategy API V2 开发、Factor Lab 因子研究、参数优化与回测、模拟/实盘多资产执行、风控与审计日志。通过 Docker Compose 部署，后端拆分为交易、策略评估、回测等多个工作进程，策略沙箱以资源限制与内核隔离执行不受信代码。文档明确声明优化结果不预测未来收益。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 研究→Python 策略→回测→模拟→实盘的完整链路
- Factor Lab：40 种因子基准、IC 保留与 BH 假发现率控制
- 策略进化搜索支持随机/网格/TPE 优化与 walk-forward 验证
- Web、移动 H5、Human API、Agent Gateway 与 MCP 多种接入方式

## 适用场景

- 本地托管量化研究流程并回测验证策略
- 用 AI Agent 生成市场研究报告与基本面分析
- 连接加密交易所与券商执行模拟或实盘交易
- 搭建多租户量化 SaaS 服务

## 场景标签

`金融量化` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L17:  Research with AI → Build in Python → Backtest → Paper trade → Go live
> L198: QuantDinger is an **open-source AI Trading OS** for independent traders, Python
> L203: - multi-provider AI research, including conversational analysis, fundamentals, filings, and news;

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `7394309eedbd` · [字段定义](../../DATASET.md)*
