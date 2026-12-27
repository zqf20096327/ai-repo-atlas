# rcourtman/Pulse

⭐ 7,411 · Go · MIT · 推送 2026-12-27 · [GitHub](https://github.com/rcourtman/Pulse) · [官网](https://pulserelay.pro) · 个人维护

**自托管监控仪表盘：为 homelab/MSP 监控 Proxmox 等基础设施并告警**

用 Go + SolidJS 编写的自托管监控与告警仪表盘，通过只读 API token 或可选统一 agent 采集 Proxmox VE/PBS/PMG、Docker/Podman、Kubernetes、TrueNAS 及 Linux/Windows/macOS 主机的健康、备份、可用性与指标历史，内置 SQLite 无需外部数据库。告警经邮件、Discord、Slack、Telegram 等通道推送。可选 AI 功能（Pulse Patrol 与 pulse-mcp）使用用户自备的 AI provider 或本地模型。MIT 许可；Pro/MSP 为单独商业产品。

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

- 单容器/单服务运行，内置 SQLite，无外部数据库依赖
- 备份覆盖检查：未保护虚拟机、过期备份、失败同步任务
- 阈值与 Ping/TCP/UDP/HTTP(S)/TLS 到期检查，多种告警通道
- 可选 Pulse Patrol 定时巡检与 pulse-mcp 供 Claude Code 等查询

## 适用场景

- 集中监控家里 Proxmox 集群和虚拟机的资源与备份状态
- 监控 Docker/Kubernetes 容器健康并在异常时收到通知
- 托管服务商按客户端隔离监控多套基础设施

## 场景标签

 · 领域:IT 基础设施监控

## 证据(README 行号)

> L13: Pulse is a self-hosted monitoring and alerting dashboard for Proxmox, Docker,
> L71: ### Optional AI & MCP
> L131: - **Community (free, MIT):** full self-hosted monitoring (not gated by system or resource count), core SSO, update

## 星数曲线

```mermaid
xychart-beta
    title "rcourtman/Pulse 星数(近 27 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 7200 --> 7431
    line [7219, 7224, 7237, 7258, 7270, 7277, 7283, 7288, 7294, 7297, 7308, 7314, 7320, 7328, 7338, 7345, 7352, 7365, 7372, 7374, 7377, 7385, 7394, 7400, 7403, 7407, 7412]
```

2026-11-28 7,219 → 2026-12-27 7,412（+193）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `592ece4673a6` · [字段定义](../../DATASET.md)*
