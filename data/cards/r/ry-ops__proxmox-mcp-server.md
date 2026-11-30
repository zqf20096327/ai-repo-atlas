# ry-ops/proxmox-mcp-server

⭐ 112 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/ry-ops/proxmox-mcp-server) · 个人维护

**让 Claude 等 MCP 客户端用自然语言管理 Proxmox 虚拟化集群**

一个 Model Context Protocol 服务器，把 Proxmox VE 的 REST API 封装为 371 个工具，覆盖 VM、LXC 容器、存储、集群/HA、Ceph、SDN、防火墙等 14 个领域，供 Claude Desktop/Code 等 MCP 客户端通过 stdio 或 HTTP 调用。通过 API token 认证，提供只读模式、禁删模式、受保护 VMID、审计日志等安全开关，并支持按 toolset 裁剪工具数量。额外接入 Proxmox Datacenter Manager 可跨集群管理。基于 Python 3.10+ 与 MCP SDK 2.x，MIT 许可，可用 uv 或 ghcr.io 镜像运行。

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

- 371 个工具覆盖 Proxmox VE API 的 14 个领域
- 只读/禁破坏性写入/受保护 VMID 等服务器端安全开关
- 内置 5 个 MCP prompts（集群健康检查、容量报告等）与集群状态 resources
- 支持 stdio 与 streamable HTTP 两种接入方式

## 适用场景

- 通过对话完成 VM 创建、克隆、迁移、快照等运维操作
- 运维前用只读模式盘点集群资源与容量
- 批量部署 Ubuntu/Kali/Windows 11 等 VM 并准备 K3s 集群环境
- 排查失败任务并按严重级别生成集群健康报告

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L12:  Talk to your Proxmox cluster. A Model Context Protocol server that gives Claude, or any MCP client, the whole Prox
> L103: - **The server** (Python, `httpx`, the MCP SDK) turns each tool call into a request to the **Proxmox VE REST API**

## 星数曲线

```mermaid
xychart-beta
    title "ry-ops/proxmox-mcp-server 星数(近 23 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 34 --> 119
    line [44, 47, 48, 50, 54, 41, 67, 75, 76, 78, 81, 84, 90, 92, 93, 95, 97, 98, 107, 110, 109, 111, 112]
```

2026-10-28 44 → 2026-11-30 112（+68）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `7856c524f8cf` · [字段定义](../../DATASET.md)*
