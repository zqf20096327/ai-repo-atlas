# rcourtman/Pulse

⭐ 7,403 · Go · MIT · 推送 2026-12-24 · [GitHub](https://github.com/rcourtman/Pulse) · [官网](https://pulserelay.pro) · 个人维护

**自托管的 Proxmox/K8s/Docker 等基础设施监控告警面板**

单容器或 Linux 服务运行（端口 7655，内置 SQLite，无需外部数据库），监控 Proxmox VE/PBS/PMG、Docker/Podman、Kubernetes、TrueNAS 与 Linux/Windows/macOS 主机的健康、备份、可用性与指标历史，通过邮件、Discord、Slack、Telegram 等渠道告警。可选 AI 功能：用自有 AI 供应商或本地模型运行 Pulse Patrol 定期巡检，并提供 pulse-mcp 供 Claude Code 等工具查询变化。个人开发者自 2025 年起维护，仓库代码 MIT。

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

- 无代理监控 Proxmox（API 只读令牌接入），覆盖备份、复制、Ceph
- 内置指标历史与 Ping/TCP/UDP/HTTP(S)/TLS 过期可用性检查
- 可选 Pulse Patrol AI 巡检与 pulse-mcp 服务器
- 提供 Community/Pro/MSP 三个版本，Community 为 MIT 自托管

## 适用场景

- 家庭实验室统一监控 Proxmox 虚拟机与容器
- 发现未受保护虚拟机、过期备份和失败同步任务
- 磁盘满、容器异常、节点离线时收到告警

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
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 7161 --> 7421
    line [7182, 7211, 7215, 7219, 7224, 7237, 7258, 7270, 7277, 7283, 7288, 7294, 7297, 7308, 7314, 7320, 7328, 7338, 7345, 7352, 7365, 7372, 7374, 7377, 7385, 7394, 7400]
```

2026-11-25 7,182 → 2026-12-24 7,400（+218）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `5a18839292a9` · [字段定义](../../DATASET.md)*
