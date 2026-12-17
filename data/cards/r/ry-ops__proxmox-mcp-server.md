# ry-ops/proxmox-mcp-server

⭐ 165 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/ry-ops/proxmox-mcp-server) · [官网](https://ry-ops.github.io/proxmox-mcp-server/) · 个人维护

**让 Claude 等 AI 助手通过 MCP 管理 Proxmox VE 集群的服务器**

开源 MCP 服务器，将 AI 助手的自然语言请求转换为对 Proxmox VE REST API（HTTPS 8006 端口，API token 或密码认证）的调用，覆盖虚拟机、容器、存储、集群、Ceph、SDN 等 14 个领域共 374 个工具，另有 89 个 Proxmox Datacenter Manager 工具。安全机制在代码层强制执行：三种模式（默认 374 工具/去破坏性 295/只读 160）、受保护 VMID 列表、任何写操作可 dry_run 预览、JSON 行审计日志、TLS 指纹固定或 CA 校验、来宾返回文本标记为数据。支持 stdio 与 HTTP 传输，需 Python 3.10+ 与 uv，或用 Docker 镜像部署，已实测 Proxmox VE 9.2/9.3。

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

- 374 个工具覆盖 14 个 Proxmox VE API 领域，另 89 个 Datacenter Manager 工具
- dry_run 预览写操作、受保护 VMID、审计日志、TLS 默认校验等代码层强制护栏
- 支持 PROXMOX_TOOLSETS 缩减工具列表（48 到 374），stdio 与 HTTP 两种传输
- 提供 Claude Desktop 一键安装的 .mcpb 包与签名 Docker 镜像（Sigstore/SBOM）

## 适用场景

- 通过对话创建、克隆、快照和启停 Proxmox 虚拟机
- 让 AI 助手巡检集群资源、任务日志并生成拓扑图
- 在只读模式下让 AI 排查问题而不允许其变更集群
- 对话式部署 Ubuntu/Kali/PDM 虚拟机搭建实验环境

## 场景标签

 · 领域:DevOps/基础设施自动化

## 证据(README 行号)

> L13:  proxmox-mcp-server is an open-source MCP server that lets Claude and other AI assistants manage Proxmox VE: 374 to
> L190: - **Your MCP client** (Claude Desktop, Claude Code, or anything that speaks MCP) starts the server and talks to it
> L192: - **The server** (Python, `httpx`, the MCP SDK) turns each tool call into a request to the **Proxmox VE REST API**

## 星数曲线

```mermaid
xychart-beta
    title "ry-ops/proxmox-mcp-server 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 76 --> 173
    line [84, 90, 92, 93, 95, 97, 98, 107, 110, 109, 111, 112, 114, 119, 122, 127, 132, 134, 137, 143, 145, 149, 154, 156, 159, 165]
```

2026-11-18 84 → 2026-12-17 165（+81）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `29c0f392d22b` · [字段定义](../../DATASET.md)*
