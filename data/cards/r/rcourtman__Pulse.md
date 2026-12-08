# rcourtman/Pulse

⭐ 7,297 · Go · MIT · 推送 2026-12-08 · [GitHub](https://github.com/rcourtman/Pulse) · [官网](https://pulserelay.pro) · 个人维护

**面向 Proxmox 等自托管基础设施的实时监控告警面板**

Pulse 是一个自托管的监控与告警仪表盘，覆盖 Proxmox VE/PBS、Docker/Podman、Kubernetes、TrueNAS 及 Linux/Windows/macOS 主机，提供指标历史、备份覆盖检查、Ping/TCP/HTTP 等可用性检查和多种渠道告警。单 Go 二进制运行，内置 SQLite，无外部数据库依赖。可选的 Pulse Patrol 可接入用户自己的 AI 提供商或本地模型执行定时检查，pulse-mcp 允许 Claude Code 等工具查询变更。社区版 MIT 许可，另有商业 Pro 与 MSP 版本。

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

- 单容器/单 Go 二进制部署，内置 SQLite 历史存储
- 无需挂载 Docker socket 即可监控容器与镜像更新
- 通过只读 API token 连接 Proxmox，通常无需 agent
- 支持 email/Discord/Slack/Telegram/ntfy/PagerDuty/webhook 等告警渠道

## 适用场景

- 为家庭实验室的 Proxmox 和 Docker 环境搭建统一监控面板
- 发现未受保护的虚拟机与失败的备份任务
- 集中查看多个 Kubernetes 集群健康状态并接收告警

## 场景标签

 · 领域:基础设施监控/运维

## 证据(README 行号)

> L13: Pulse is a self-hosted monitoring and alerting dashboard for Proxmox, Docker,
> L63: ### Optional AI & MCP
> L116: - **Community (free, MIT):** full self-hosted monitoring (not gated by system or resource count), core SSO, update

## 星数曲线

```mermaid
xychart-beta
    title "rcourtman/Pulse 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 7038 --> 7317
    line [7061, 7074, 7079, 7090, 7102, 7109, 7116, 7122, 7129, 7135, 7144, 7149, 7154, 7162, 7182, 7211, 7215, 7219, 7224, 7237, 7258, 7270, 7277, 7283, 7288, 7294, 7294]
```

2026-11-08 7,061 → 2026-12-08 7,294（+233）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `f038fb5fddf9` · [字段定义](../../DATASET.md)*
