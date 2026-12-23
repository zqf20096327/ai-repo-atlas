# rcourtman/Pulse

⭐ 7,394 · Go · MIT · 推送 2026-12-22 · [GitHub](https://github.com/rcourtman/Pulse) · [官网](https://pulserelay.pro) · 个人维护

**自托管监控面板：实时监控 Proxmox 等基础设施并在异常时告警**

面向 Proxmox VE/PBS、Docker、Kubernetes、TrueNAS 及 Linux/Windows/macOS 主机的自托管监控与告警面板。单个 Go 二进制加内置 SQLite 跟踪主机健康、备份覆盖、可用性检查与指标历史，通过邮件、Discord、Slack、Telegram 等渠道告警；阈值与 Ping/TCP/UDP/HTTP(S)/TLS 到期检查。可选的 Pulse Patrol 用用户自备的 AI 提供商或本地模型做定时检查，pulse-mcp 支持 Claude Code 等客户端查询变更。仓库本体为 MIT 社区版，Pro 与 MSP 为独立商业产品。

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

- 无需外部数据库，单 Go 二进制内置 SQLite 指标历史（amd64/arm64）
- 备份覆盖审计：发现未受保护的虚拟机、过期备份与失败的同步任务
- 多渠道告警：邮件、Discord、Slack、Telegram、ntfy、Gotify、Pushover、PagerDuty、webhook
- 可选 Pulse Patrol（接入自备 AI 提供商/本地模型）与 pulse-mcp 服务器

## 适用场景

- 家庭实验室或数据中心统一监控 Proxmox、Docker、Kubernetes
- 监控备份任务并及时发现失败的备份与同步作业
- 磁盘写满、容器异常、节点离线时收到告警
- MSP 按客户隔离管理多套基础设施

## 场景标签

 · 领域:运维/基础设施监控

## 证据(README 行号)

> L13: Pulse is a self-hosted monitoring and alerting dashboard for Proxmox, Docker,
> L63: ### Optional AI & MCP
> L116: - **Community (free, MIT):** full self-hosted monitoring (not gated by system or resource count), core SSO, update

## 星数曲线

```mermaid
xychart-beta
    title "rcourtman/Pulse 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 7139 --> 7417
    line [7162, 7182, 7211, 7215, 7219, 7224, 7237, 7258, 7270, 7277, 7283, 7288, 7294, 7297, 7308, 7314, 7320, 7328, 7338, 7345, 7352, 7365, 7372, 7374, 7377, 7385, 7394]
```

2026-11-24 7,162 → 2026-12-23 7,394（+232）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `1c0a8eea40f7` · [字段定义](../../DATASET.md)*
