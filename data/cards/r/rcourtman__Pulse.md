# rcourtman/Pulse

⭐ 7,400 · Go · MIT · 推送 2026-12-23 · [GitHub](https://github.com/rcourtman/Pulse) · [官网](https://pulserelay.pro) · 个人维护

**自托管监控面板：集中盯 Proxmox/Docker/K8s 健康与备份并告警**

单 Go 二进制 + 内置 SQLite 的自托管监控与告警仪表盘，采集 Proxmox VE/PBS/PMG、Docker/Podman、Kubernetes、TrueNAS 及 Linux/Windows/macOS 主机与健康数据，提供指标历史图表、备份覆盖检查、Ping/TCP/HTTP/TLS 到期等可用性探测，并通过邮件、Discord、Slack、Telegram、webhook 等通道告警。可选 AI 功能（Pulse Patrol、pulse-mcp）可接入用户自备的 AI provider 或本地模型。社区版 MIT 免费，Pro/MSP 为付费版。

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

- 单一轻量服务器内置 SQLite 历史存储，无需外部数据库
- 监控 Proxmox VE/PBS、Docker/Podman、Kubernetes、TrueNAS 等多平台
- 阈值与 Ping/TCP/UDP/HTTP(S)/TLS 到期检查，多渠道告警
- 可选 Pulse Patrol 与 pulse-mcp，支持自备 AI provider 或本地模型

## 适用场景

- 家庭实验室集中监控 Proxmox 虚拟机和备份状态
- 盯 Docker/K8s 容器健康并在异常时收到通知
- 检查哪些虚拟机缺少备份保护
- 通过 Claude Code 询问 overnight 期间监控对象的变化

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
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 7161 --> 7421
    line [7182, 7211, 7215, 7219, 7224, 7237, 7258, 7270, 7277, 7283, 7288, 7294, 7297, 7308, 7314, 7320, 7328, 7338, 7345, 7352, 7365, 7372, 7374, 7377, 7385, 7394, 7400]
```

2026-11-25 7,182 → 2026-12-24 7,400（+218）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `f24fb15195d5` · [字段定义](../../DATASET.md)*
