# ry-ops/proxmox-mcp-server

⭐ 132 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/ry-ops/proxmox-mcp-server) · 个人维护

**让 AI 助手通过 MCP 管理 Proxmox 虚拟化集群的服务器**

一个 Model Context Protocol 服务器，向 Claude 或任意 MCP 客户端暴露 Proxmox VE API：371 个工具覆盖 VM、LXC 容器、存储、集群/HA、Ceph、SDN、防火墙、证书等 14 个领域，接入 Datacenter Manager 另有 89 个工具。通过 stdio 或 HTTP 与客户端通信，经 HTTPS 调用 Proxmox REST API（8006 端口），支持 API token 或密码认证。安全机制包括只读模式（159 个读工具）、工具只读/破坏性标注、protected guests 与审计日志；内置 5 个 MCP prompts 与 live 状态 resources。需 Python 3.10+ 与 uv 或 Docker，面向 Proxmox VE 6.0+。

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

- 371 个工具覆盖 14 个 API 领域，含集群、HA、Ceph、SDN
- 只读模式在服务器内拦截写请求，破坏性工具带标注
- 自然语言部署 Ubuntu/Kali/PDM 等 VM 的 appliance 工具
- 内置 prompts（cluster_health_check 等）与 MCP resources

## 适用场景

- 在 Claude 里用对话管理家庭实验室的 Proxmox 集群
- 让 AI 助手执行快照、克隆、迁移等虚拟机运维操作
- 通过对话批量部署带 SSH 密钥和固定 IP 的 VM
- 用只读模式让助手检查集群健康与容量报告

## 场景标签

 · 领域:基础设施运维/虚拟化管理

## 证据(README 行号)

> L13:  Talk to your Proxmox cluster. A Model Context Protocol server that gives Claude, or any MCP client, the whole Prox
> L89: - **The server** (Python, `httpx`, the MCP SDK) turns each tool call into a request to the **Proxmox VE REST API** 

## 星数曲线

```mermaid
xychart-beta
    title "ry-ops/proxmox-mcp-server 星数(近 23 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 32 --> 141
    line [41, 67, 75, 76, 78, 81, 84, 90, 92, 93, 95, 97, 98, 107, 110, 109, 111, 112, 114, 119, 122, 127, 132]
```

2026-11-06 41 → 2026-12-06 132（+91）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `457b7d364f62` · [字段定义](../../DATASET.md)*
