# ry-ops/proxmox-mcp-server

⭐ 177 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/ry-ops/proxmox-mcp-server) · [官网](https://ry-ops.github.io/proxmox-mcp-server/) · 个人维护

**让 Claude 等 AI 助手管理 Proxmox VE 集群的 MCP 服务器（374 工具）**

以 MCP 服务器形式接入 Claude Desktop、Claude Code 等客户端，把工具调用转为对 Proxmox VE REST API 的 HTTPS 请求，覆盖 VM、容器、存储、集群、Ceph、SDN 等 14 个区域共 374 个工具，另有面向 Proxmox Datacenter Manager 的 89 个工具。安全机制在代码层强制：只读模式、写操作 dry_run 预览、受保护 VMID 清单、JSON-lines 审计日志、TLS 指纹/CA 校验、不可信文本标记为数据，并支持按工具集缩小工具列表。已在 Proxmox VE 9.2/9.3 单节点实测。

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

- 374 个工具覆盖 14 个 Proxmox VE API 区域，另含 89 个 Datacenter Manager 工具
- 三层安全强制：只读模式（API 客户端层复核）、任意写操作 dry_run、受保护 VMID
- 审计日志、不可信文本标记、TLS 指纹/CA 校验默认启用
- 支持 stdio 与 HTTP 两种传输，HTTP 模式下每客户端独立 token 与角色

## 适用场景

- 用自然语言查询和操作 Proxmox 集群的 VM、存储与任务
- 通过对话批量部署 Ubuntu/Kali 等 VM 搭建实验环境
- 在只读或禁删模式下让 AI 助手安全巡检基础设施

## 场景标签

 · 领域:基础设施自动化/虚拟化管理

## 证据(README 行号)

> L13:  proxmox-mcp-server is an open-source MCP server that lets Claude and other AI assistants manage Proxmox VE: 374 to
> L190: - **Your MCP client** (Claude Desktop, Claude Code, or anything that speaks MCP) starts the server and talks to it

## 星数曲线

```mermaid
xychart-beta
    title "ry-ops/proxmox-mcp-server 星数(近 26 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 100 --> 184
    line [107, 110, 109, 111, 112, 114, 119, 122, 127, 132, 134, 137, 143, 145, 149, 154, 156, 159, 165, 167, 168, 170, 171, 173, 175, 177]
```

2026-11-26 107 → 2026-12-25 177（+70）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `4b828f9225d6` · [字段定义](../../DATASET.md)*
