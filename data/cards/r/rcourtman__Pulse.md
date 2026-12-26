# rcourtman/Pulse

⭐ 7,407 · Go · MIT · 推送 2026-12-25 · [GitHub](https://github.com/rcourtman/Pulse) · [官网](https://pulserelay.pro) · 个人维护

**自托管的 Proxmox/Docker/K8s 等基础设施监控告警面板**

Go 编写的单体自托管监控与告警服务器：接入 Proxmox VE/PBS/PMG、Docker/Podman、Kubernetes、TrueNAS 与 Linux/Windows/macOS 主机，内置 SQLite 记录指标历史（CPU/内存/磁盘/网络），无需外部数据库；提供备份覆盖检查、Ping/TCP/HTTP/TLS 可用性探测，并经邮件、Discord、Slack、Telegram、webhook 等通道告警。可选启用 Pulse Patrol：用用户自备的 AI 提供商或本地模型定期巡检，pulse-mcp 供 Claude Code 等查询变更。开源 Community 版为 MIT，另有商业 Pro 与 MSP 版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单容器/单服务运行，内置 SQLite，无外部数据库，典型占用 200-250 MiB RAM
- 监控 Proxmox VE/PBS/PMG、Docker/Podman、Kubernetes、TrueNAS 及三大桌面主机
- 通过只读 API token 连接 Proxmox，多数场景无需安装主机 agent
- 可选 Pulse Patrol AI 巡检与 pulse-mcp 服务器

## 适用场景

- 集中监控家用实验室的多台 Proxmox 节点与容器
- 检查虚拟机备份覆盖情况并在备份失败时收到告警
- 为 MSP 场景按客户端隔离监控工作区

## 场景标签

 · 领域:运维/基础设施监控

## 证据(README 行号)

> L13: Pulse is a self-hosted monitoring and alerting dashboard for Proxmox, Docker,
> L71: ### Optional AI & MCP
> L131: - **Community (free, MIT):** full self-hosted monitoring (not gated by system or resource count), core SSO, update

## 星数曲线

```mermaid
xychart-beta
    title "rcourtman/Pulse 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 7196 --> 7426
    line [7215, 7219, 7224, 7237, 7258, 7270, 7277, 7283, 7288, 7294, 7297, 7308, 7314, 7320, 7328, 7338, 7345, 7352, 7365, 7372, 7374, 7377, 7385, 7394, 7400, 7403, 7407]
```

2026-11-27 7,215 → 2026-12-26 7,407（+192）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `d20d781df80a` · [字段定义](../../DATASET.md)*
