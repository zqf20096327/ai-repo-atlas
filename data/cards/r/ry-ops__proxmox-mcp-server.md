# ry-ops/proxmox-mcp-server

⭐ 194 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/ry-ops/proxmox-mcp-server) · [官网](https://ry-ops.github.io/proxmox-mcp-server/) · 个人维护

**让 Claude 等 AI 助手管理 Proxmox VE 集群的 MCP 服务器**

开源 MCP 服务器，通过 374 个工具让 AI 助手管理 Proxmox VE 的虚拟机、容器、存储、集群、Ceph、SDN 等资源，另为 Proxmox Datacenter Manager 提供 89 个工具。安全机制包括只读模式、写操作 dry_run 预览、受保护 VM 列表、审计日志、默认校验 TLS 证书，以及将来自 guest 的不可信文本标记为数据。支持 stdio 与 HTTP 传输、按客户端分配角色，可通过 Claude Desktop 安装包、uv 源码或 Docker 镜像运行。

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

- 374 个 Proxmox VE 工具覆盖 14 个领域，另含 89 个 Datacenter Manager 工具
- 三模式与开关：全部/无破坏性（295）/只读（161），加受保护 VMID 与工具级 deny list
- 写操作 dry_run 预览、JSON 审计日志、TLS 指纹/CA 默认校验
- 镜像经 Sigstore 签名并附 SBOM，自然语言部署 Ubuntu/Kali/PDM 虚拟机

## 适用场景

- 用 Claude Desktop 或 Claude Code 对话式管理家庭实验室的 Proxmox 集群
- 只读模式让 AI 查询集群资源、任务与拓扑而不改动
- 让 AI 批量创建带 SSH key 的虚拟机以组建 K3s 集群
- 以 dry_run 预览写操作配置变更后再执行

## 场景标签

 · 领域:运维/基础设施自动化

## 证据(README 行号)

> L13:  proxmox-mcp-server is an open-source MCP server that lets Claude and other AI assistants manage Proxmox VE: 374 to
> L59: You need **Python 3.10+** with `uv`, or Docker, and **Proxmox VE 6.0 or later**.

## 星数曲线

```mermaid
xychart-beta
    title "ry-ops/proxmox-mcp-server 星数(近 26 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 106 --> 202
    line [114, 119, 122, 127, 132, 134, 137, 143, 145, 149, 154, 156, 159, 165, 167, 168, 170, 171, 173, 175, 177, 180, 181, 186, 191, 194]
```

2026-12-02 114 → 2026-12-31 194（+80）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `71e40c992efa` · [字段定义](../../DATASET.md)*
