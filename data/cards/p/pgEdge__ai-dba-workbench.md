# pgEdge/ai-dba-workbench

⭐ 51 · Go · PostgreSQL · 推送 2026-11-27 · [GitHub](https://github.com/pgEdge/ai-dba-workbench) · [官网](https://docs.pgedge.com/ai-dba-workbench) · 组织维护

**给 PostgreSQL DBA 的监控管理台：可选 AI 代理辅助诊断**

统一的 PostgreSQL v15+ 实例监控与管理环境，支持 Supabase 与 Amazon RDS 等实例。由四个组件构成：Collector 采集指标存入集中数据存储，Server 提供 MCP 工具与资源，Alerter 按阈值与 AI 异常检测生成告警，Client 提供 Web 界面。用户可用自然语言查询、分析和管理分布式集群；LLM 支持在云端模型（Claude）与本地 Ollama 模型间切换，以适配离线环境。提供二进制包、源码构建、Docker 与软件源包四种安装方式。AI 代理为可选项。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | PostgreSQL |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四组件架构：Collector / MCP Server / Alerter / Web Client
- 通过 MCP 将 Spock 复制状态、集群配置、运维指标暴露给语言模型
- 支持云端 LLM（Claude）与本地 Ollama 模型切换，适配离线环境
- 提供二进制、源码、Docker、软件源包四种安装方式

## 适用场景

- 统一监控多个 PostgreSQL/Supabase/RDS 实例
- 用自然语言查询与分析分布式集群指标
- 在离线或安全环境下用本地模型做数据库诊断

## 场景标签

 · 领域:数据库运维/监控

## 证据(README 行号)

> L15: The pgEdge AI DBA Workbench is a unified environment for monitoring and
> L17: RDS, with an optional AI agent. The Workbench watches every instance,
> L21: The Workbench combines a Model Context Protocol (MCP) Server with a

## 星数曲线

```mermaid
xychart-beta
    title "pgEdge/ai-dba-workbench 星数(近 6 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-21", "2026-12-01"]
    y-axis "stars" 48 --> 52
    line [49, 50, 49, 50, 51, 51]
```

2026-10-29 49 → 2026-12-01 51（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `9068c21e3b6e` · [字段定义](../../DATASET.md)*
