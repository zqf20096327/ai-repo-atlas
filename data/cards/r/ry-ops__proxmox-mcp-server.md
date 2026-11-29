# ry-ops/proxmox-mcp-server

⭐ 111 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/ry-ops/proxmox-mcp-server) · 个人维护

**面向 MCP 客户端的 Proxmox VE 集群管理服务器，370 个工具**

一个 Model Context Protocol 服务器，将 Proxmox VE API 以 370 个工具暴露给 Claude 等 MCP 客户端，覆盖节点、QEMU 虚机、LXC 容器、存储备份、集群 HA、防火墙、Ceph、SDN 等 14 个领域。支持 stdio 与 streamable HTTP 两种传输，内置 5 个 MCP prompts 与集群状态 resources；提供只读模式、隐藏破坏性工具、受保护 VMID、审计日志等安全开关，并可通过 Proxmox Datacenter Manager 跨集群操作。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 370 个工具覆盖 Proxmox VE API 的 14 个领域
- 只读模式与破坏性工具隐藏开关，工具带 readOnlyHint/destructiveHint 标注
- 内置 5 个 MCP prompts（集群健康检查、容量报告等）与集群状态 resources
- 支持 PROXMOX_TOOLSETS 按需加载工具以减少上下文占用

## 适用场景

- 通过对话管理 Proxmox 集群中的虚机、容器与存储
- 让 AI 助手执行集群健康检查与容量报告
- 以只读模式对集群做监控查询
- 用自然语言按镜像一键部署 Ubuntu/Kali/Windows 11 虚机

## 场景标签

 · 领域:基础设施/运维工具

## 证据(README 行号)

> L14:  Talk to your Proxmox cluster. A Model Context Protocol server that gives Claude, or any MCP client, the whole Prox
> L105: - **The server** (Python, `httpx`, the MCP SDK) turns each tool call into a request to the **Proxmox VE REST API**

## 星数曲线

```mermaid
xychart-beta
    title "ry-ops/proxmox-mcp-server 星数(近 23 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 34 --> 118
    line [42, 44, 47, 48, 50, 54, 41, 67, 75, 76, 78, 81, 84, 90, 92, 93, 95, 97, 98, 107, 110, 109, 111]
```

2026-10-27 42 → 2026-11-29 111（+69）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `8e39a3a26542` · [字段定义](../../DATASET.md)*
