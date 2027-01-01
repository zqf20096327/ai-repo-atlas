# rcourtman/Pulse

⭐ 7,432 · Go · MIT · 推送 2026-12-31 · [GitHub](https://github.com/rcourtman/Pulse) · [官网](https://pulserelay.pro) · 个人维护

**自托管的 Proxmox/Docker/K8s 实时监控与告警面板**

Pulse 是面向自托管基础设施的监控与告警仪表盘，覆盖 Proxmox VE/PBS/PMG、Docker/Podman、Kubernetes、TrueNAS 与 Linux/Windows/macOS 主机，内置 SQLite 指标历史而无需外部数据库，并通过邮件、Discord、Slack、Telegram、ntfy、Gotify、Pushover、PagerDuty 或 webhook 发送告警。可选的 AI 部分：Pulse Patrol 使用用户自带的 AI 提供商或本地模型定期巡检监控项，pulse-mcp 使 Claude Code、Codex、OpenCode 可查询变化。以单个容器或 Linux 服务运行在 7655 端口，建议 1-2 vCPU、1 GiB RAM。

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

- 无代理方式经只读 API token 接入 Proxmox VE/PBS/PMG
- 内置 SQLite 指标历史，无需外部数据库
- 多通道告警：邮件/Discord/Slack/Telegram/ntfy/Gotify/Pushover/PagerDuty/webhook
- 可选 Pulse Patrol AI 巡检与 pulse-mcp 集成

## 适用场景

- 集中监控家庭实验室的 Proxmox、Docker 与 Kubernetes 集群
- 在备份失败、磁盘写满、容器异常、节点掉线时收到告警
- 通过 MCP 让 Claude Code 查询夜间发生了什么变化

## 场景标签

 · 领域:基础设施监控/运维

## 证据(README 行号)

> L13: Pulse is a self-hosted monitoring and alerting dashboard for Proxmox, Docker,
> L63: ### Optional AI & MCP
> L123: - **Community (free, MIT):** full self-hosted monitoring (not gated by system or resource count), core SSO, update

## 星数曲线

```mermaid
xychart-beta
    title "rcourtman/Pulse 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 7254 --> 7448
    line [7270, 7277, 7283, 7288, 7294, 7297, 7308, 7314, 7320, 7328, 7338, 7345, 7352, 7365, 7372, 7374, 7377, 7385, 7394, 7400, 7403, 7407, 7412, 7411, 7420, 7426, 7432]
```

2026-12-03 7,270 → 2027-01-01 7,432（+162）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `c94368fbf815` · [字段定义](../../DATASET.md)*
