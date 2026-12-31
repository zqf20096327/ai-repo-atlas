# apache/hertzbeat

⭐ 7,712 · Java · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/apache/hertzbeat) · [官网](https://hertzbeat.apache.org/) · 组织维护 · 中文 README

**企业级实时监控告警平台，内置 AI 分析能力**

Apache HertzBeat 是一个实时可观测性平台，将指标采集、日志采集、告警处理与消息分发集成到同一平台。无 Agent 架构，兼容 Prometheus 协议，支持通过在线配置 YML 模板采集 Http/Jmx/Ssh/Snmp/Jdbc 等协议的指标，覆盖数据库、操作系统、中间件、网络等监控类型。内置 HertzBeat AI 交互功能与 MCP Server 能力，告警可通过邮件、Slack、钉钉、微信等渠道分发，并支持状态页构建、多采集器集群横向扩展与云边协同。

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

- 采集、分析、告警、通知一体化平台，内置 MCP Server 能力
- 无 Agent 架构，兼容 Prometheus，通过 YML 模板在线配置采集
- 告警统一处理：阈值规则、分组收敛、静默、抑制
- 支持 Docker/安装包/源码/docker-compose/Kubernetes Helm 多种部署方式

## 适用场景

- 统一监控企业内的应用服务、数据库、操作系统与中间件
- 汇聚多来源告警并分发到钉钉、微信、Slack 等渠道
- 为对外服务搭建实时状态页
- 云边协同与多隔离网络环境下的监控采集

## 场景标签

 · 领域:运维/可观测性

## 证据(README 行号)

> L21: Apache HertzBeat™ is an AI-powered next-generation open source real-time observability system. Unified metrics and 
> L25: - Integrates **collection + analysis + alerting + notification** into one platform, with new AI-powered interaction

## 星数曲线

```mermaid
xychart-beta
    title "apache/hertzbeat 星数(近 24 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 7458 --> 7735
    line [7481, 7484, 7486, 7487, 7490, 7492, 7494, 7495, 7497, 7498, 7500, 7501, 7502, 7503, 7506, 7510, 7549, 7574, 7581, 7590, 7595, 7637, 7706, 7712]
```

2026-12-02 7,481 → 2026-12-31 7,712（+231）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `08842d893541` · [字段定义](../../DATASET.md)*
