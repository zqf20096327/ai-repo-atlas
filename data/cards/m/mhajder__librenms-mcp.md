# mhajder/librenms-mcp

⭐ 48 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/mhajder/librenms-mcp) · [官网](https://pypi.org/project/librenms-mcp/) · 个人维护

**让 AI agent 通过 MCP 查询和管理 LibreNMS 网络监控**

基于 Python 的 Model Context Protocol (MCP) 服务器，将 LibreNMS 网络监控数据与操作以工具形式暴露给 AI agent：覆盖设备/端口/库存/位置/分组、告警与告警规则、事件日志/syslog、图表、计费、BGP/OSPF/VRF、ARP/FDB 查询、传感器、服务与 Oxidized 配置等百余个工具。支持读写操作、只读模式、基于标签的工具过滤、速率限制、SSL/TLS 与审计日志。提供 PyPI、源码与 Docker 三种安装方式，需配置 LibreNMS URL 与 token。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 上百个 MCP 工具覆盖设备、端口、告警、日志、计费、路由与配置备份等 LibreNMS 功能
- 只读模式与基于标签的工具过滤保障安全
- 速率限制、SSL/TLS、审计日志等安全与运维特性
- 支持 PyPI/uvx、源码与 Docker 三种部署方式，HTTP Streamable 传输

## 适用场景

- 通过 Claude 等 MCP 客户端自然语言查询网络设备状态与告警
- AI agent 执行网络运维任务如确认告警、维护模式切换
- 只读模式接入用于安全监控查询

## 场景标签

 · 领域:网络运维/AI 工具集成

## 证据(README 行号)

> L3: **Let AI agents query and manage LibreNMS network monitoring through the Model Context Protocol**
> L15: LibreNMS MCP Server is a Python-based Model Context Protocol (MCP) server designed to provide advanced, programmabl

## 星数曲线

```mermaid
xychart-beta
    title "mhajder/librenms-mcp 星数(近 6 点)"
    x-axis ["2026-11-22", "2026-11-28", "2026-11-29", "2026-12-10", "2026-12-18", "2026-12-21"]
    y-axis "stars" 43 --> 49
    line [44, 45, 46, 47, 48, 48]
```

2026-11-22 44 → 2026-12-21 48（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `8b468dd5a72c` · [字段定义](../../DATASET.md)*
