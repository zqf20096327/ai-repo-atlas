# ry-ops/proxmox-mcp-server

⭐ 127 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/ry-ops/proxmox-mcp-server) · 个人维护

**给 Proxmox 集群管理员的 MCP 服务器：用自然语言管理虚拟机**

基于 Python 与 MCP SDK 2 的 Model Context Protocol 服务器，把 Proxmox VE REST API 暴露为 371 个工具，覆盖节点、QEMU 虚拟机、LXC 容器、存储、集群与 HA、Ceph、防火墙、SDN 等 14 个领域；接入 Proxmox Datacenter Manager 可增加 89 个跨集群工具。通过 stdio 或 HTTP 与 MCP 客户端通信，支持只读模式、破坏性工具隐藏、受保护 VMID、审计日志、角色（read/operator/admin）与任务等待；按询问部署 Ubuntu/Kali/Windows 11 等虚拟机，附带 5 个 MCP prompts 与集群状态资源。需 Python 3.10+，可经 uv 源码或 ghcr.io Docker 镜像运行。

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

- 371 个工具覆盖 14 个 API 领域（VM、容器、存储、Ceph、SDN 等）
- 只读开关、破坏性工具隐藏、受保护 VMID 与逐条写操作审计日志
- 接入 Datacenter Manager 获得 89 个跨集群工具，含跨集群迁移
- deploy_kali_vm 等按询问部署：官方镜像、校验、无人值守安装

## 适用场景

- 在 Claude Desktop/Code 中用对话查询、克隆、迁移、快照 Proxmox 虚拟机
- 一条连接管理 Datacenter Manager 下的多个集群与备份服务器
- 以只读模式把集群监控交给 MCP 客户端而不授予写权限
- 为 K3s 集群批量准备带静态 IP 的 Ubuntu 虚拟机

## 场景标签

 · 领域:基础设施运维/虚拟化管理

## 证据(README 行号)

> L12:  Talk to your Proxmox cluster. A Model Context Protocol server that gives Claude, or any MCP client, the whole Prox
> L103: - **The server** (Python, `httpx`, the MCP SDK) turns each tool call into a request to the **Proxmox VE REST API**

## 星数曲线

```mermaid
xychart-beta
    title "ry-ops/proxmox-mcp-server 星数(近 23 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 33 --> 135
    line [54, 41, 67, 75, 76, 78, 81, 84, 90, 92, 93, 95, 97, 98, 107, 110, 109, 111, 112, 114, 119, 122, 127]
```

2026-11-02 54 → 2026-12-05 127（+73）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `6f573ed51401` · [字段定义](../../DATASET.md)*
