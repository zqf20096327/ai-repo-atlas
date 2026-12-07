# ry-ops/proxmox-mcp-server

⭐ 134 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/ry-ops/proxmox-mcp-server) · [官网](https://ry-ops.github.io/proxmox-mcp-server/) · 个人维护

**面向 MCP 客户端的 Proxmox VE 管理服务器，提供 372 个工具**

一个 Model Context Protocol 服务器，将 Proxmox VE API 暴露给 Claude 等 MCP 客户端：覆盖虚拟机、LXC 容器、存储、集群、HA、Ceph、SDN 等 14 个区域共 372 个工具，另有 Proxmox Datacenter Manager 的 89 个工具。以 stdio 或 HTTP 运行，支持只读模式、受保护客户机、工具集筛选、内置提示词工作流与任务等待。通过 API token 或密码认证调用 Proxmox REST API（端口 8006）。需要 Python 3.10+ 与 Proxmox VE 6.0+。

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

- 372 个工具覆盖 14 个 API 区域，另含 Datacenter Manager 89 个工具
- 只读模式在服务器端拒绝写请求，工具标注 read-only/destructive
- 内置 5 个 MCP 提示词工作流与 8 类实时集群状态资源
- 支持 stdio/HTTP、API token 或密码认证、审计日志

## 适用场景

- 通过对话管理 Proxmox 集群的虚拟机与容器
- 用自然语言部署 Ubuntu、Kali、PDM 等虚拟机
- 做集群健康检查、容量报告与失败任务排查

## 场景标签

 · 领域:虚拟化/基础设施运维工具

## 证据(README 行号)

> L14:  Talk to your Proxmox cluster. A Model Context Protocol server that gives Claude, or any MCP client, the whole Prox
> L86:  MCP clients talk to proxmox-mcp-server over stdio or HTTP; the server calls the Proxmox VE API over HTTPS on port 

## 星数曲线

```mermaid
xychart-beta
    title "ry-ops/proxmox-mcp-server 星数(近 24 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 32 --> 143
    line [41, 67, 75, 76, 78, 81, 84, 90, 92, 93, 95, 97, 98, 107, 110, 109, 111, 112, 114, 119, 122, 127, 132, 134]
```

2026-11-07 41 → 2026-12-07 134（+93）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `f64740c60e6f` · [字段定义](../../DATASET.md)*
