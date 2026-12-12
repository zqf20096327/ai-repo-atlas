# mhajder/librenms-mcp

⭐ 47 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/mhajder/librenms-mcp) · [官网](https://pypi.org/project/librenms-mcp/) · 个人维护

**让 AI agent 通过 MCP 查询和管理 LibreNMS 网络监控的 Python 服务器**

基于 Python 的 Model Context Protocol 服务器，将 LibreNMS 网络监控系统的数据与操作暴露为 MCP 工具，覆盖设备/端口/清单/位置/告警规则/事件日志/syslog/流量图/计费/BGP/OSPF/VRF/ARP/FDB/传感器/Oxidized 配置等约百个工具。支持读写两种操作，可配置只读模式、基于标签的工具过滤、速率限制、TLS 校验，提供 PyPI、源码与 GitHub Packages Docker 镜像三种部署方式，运行需有效的 LibreNMS URL 与 token。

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

- 约百个 MCP 工具覆盖设备、端口、告警、路由、计费、传感器等 LibreNMS 资源
- 只读模式、标签过滤与速率限制等安全机制
- Docker 镜像以 HTTP Streamable 传输在 8000 端口提供 /mcp 端点
- 图形以 MCP 图像返回 PNG，斜杠接口名按端口 ID 重试以兼容反向代理

## 适用场景

- 让 Claude 等 MCP 客户端查询网络设备状态、告警与流量图
- 通过自然语言助手执行设备增删、告警确认等管理操作
- 在只读模式下安全地将监控数据接入自动化工作流

## 场景标签

 · 领域:网络运维/监控集成

## 证据(README 行号)

> L3: **Let AI agents query and manage LibreNMS network monitoring through the Model Context Protocol**
> L15: LibreNMS MCP Server is a Python-based Model Context Protocol (MCP) server designed to provide advanced, programmabl

## 星数曲线

```mermaid
xychart-beta
    title "mhajder/librenms-mcp 星数(近 7 点)"
    x-axis ["2026-11-13", "2026-11-15", "2026-11-20", "2026-11-28", "2026-11-29", "2026-12-10", "2026-12-12"]
    y-axis "stars" 41 --> 48
    line [42, 43, 44, 45, 46, 47, 47]
```

2026-11-13 42 → 2026-12-12 47（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `787c5a4a48cd` · [字段定义](../../DATASET.md)*
