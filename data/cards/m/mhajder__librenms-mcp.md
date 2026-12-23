# mhajder/librenms-mcp

⭐ 48 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/mhajder/librenms-mcp) · [官网](https://pypi.org/project/librenms-mcp/) · 个人维护

**让 AI agent 通过 MCP 查询和管理 LibreNMS 网络监控**

基于 Python 的 Model Context Protocol 服务器，将 LibreNMS 网络监控系统的数据与管理功能暴露为 MCP 工具，覆盖设备、端口、库存、位置、告警规则、事件/系统日志、图形、计费、BGP/OSPF/VRF、ARP/FDB、传感器与 Oxidized 配置等上百个工具。提供只读模式限制写操作、基于标签的工具过滤、速率限制、SSL/TLS 与审计日志。面向需要将网络监控数据接入 AI 代理与自动化流程的网络运维人员。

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

- 百余个 MCP 工具覆盖设备/端口/告警/路由/计费/日志等 LibreNMS 功能
- 只读模式、标签过滤工具、速率限制等安全机制
- 支持 PyPI、源码与 Docker（HTTP Streamable，端口 8000）部署
- 图形以 MCP 图像（PNG）形式返回供客户端显示

## 适用场景

- 让 AI 助手查询网络设备状态、告警与流量图形
- 通过对话式代理执行设备维护模式、告警确认等运维操作
- 在网络自动化工作流中集成 LibreNMS 数据访问

## 场景标签

 · 领域:网络运维/监控工具集成

## 证据(README 行号)

> L3: **Let AI agents query and manage LibreNMS network monitoring through the Model Context Protocol**
> L15: LibreNMS MCP Server is a Python-based Model Context Protocol (MCP) server designed to provide advanced, programmabl
> L157: ## 🧰 Available Tools

## 星数曲线

```mermaid
xychart-beta
    title "mhajder/librenms-mcp 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-11-28", "2026-11-29", "2026-12-10", "2026-12-18", "2026-12-23"]
    y-axis "stars" 43 --> 49
    line [44, 45, 46, 47, 48, 48]
```

2026-11-24 44 → 2026-12-23 48（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `eda3db481da1` · [字段定义](../../DATASET.md)*
