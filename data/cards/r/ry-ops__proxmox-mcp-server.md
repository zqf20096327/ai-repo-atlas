# ry-ops/proxmox-mcp-server

⭐ 134 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/ry-ops/proxmox-mcp-server) · [官网](https://ry-ops.github.io/proxmox-mcp-server/) · 个人维护

**让 Claude 等 AI 助手管理 Proxmox VE 集群的 MCP 服务器**

开源 MCP 服务器，将 Claude 等 AI 助手接入 Proxmox VE REST API：提供 372 个覆盖 VM、容器、存储、集群、Ceph、SDN 等领域的工具，另含 89 个 Proxmox Datacenter Manager 工具。安全机制在代码层强制执行：只读模式、写操作 dry run、受保护 VM ID 清单、JSON 行审计日志、默认校验 TLS 指纹、来宾文本标记为数据。支持 stdio 与 HTTP 两种传输，通过 API token 或密码认证，已在 Proxmox VE 9.2/9.3 实测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 372 个工具覆盖 14 个 API 区域，另有 89 个 Datacenter Manager 工具
- 代码层强制的安全护栏：三档模式（372/294/159 工具）、dry run、保护清单、审计日志
- 支持 PROXMOX_TOOLSETS 将工具数从 48 到 372 缩放
- 支持 Claude Desktop 一键安装包（.mcpb）、uv 克隆运行与 Docker 多架构镜像

## 适用场景

- 通过自然语言查询集群 VM 状态、存储与任务日志
- 让 AI 助手批量部署 Ubuntu/Kali VM 并配置 SSH key
- 以只读模式连接 AI 助手，限制其仅能查看集群信息

## 场景标签

 · 领域:基础设施管理/DevOps

## 证据(README 行号)

> L13:  proxmox-mcp-server is an open-source MCP server that lets Claude and other AI assistants manage Proxmox VE: 372 to
> L190: - **Your MCP client** (Claude Desktop, Claude Code, or anything that speaks MCP) starts the server and talks to it

## 星数曲线

```mermaid
xychart-beta
    title "ry-ops/proxmox-mcp-server 星数(近 24 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 61 --> 140
    line [67, 75, 76, 78, 81, 84, 90, 92, 93, 95, 97, 98, 107, 110, 109, 111, 112, 114, 119, 122, 127, 132, 134, 134]
```

2026-11-08 67 → 2026-12-08 134（+67）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `b688f93c0060` · [字段定义](../../DATASET.md)*
