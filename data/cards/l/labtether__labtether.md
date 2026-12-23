# labtether/labtether

⭐ 119 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/labtether/labtether) · [官网](https://labtether.com) · 组织维护

**自托管 homelab 统一管理 hub：聚合 Proxmox/TrueNAS/Docker 等设备**

用 Rust 编写的自托管基础设施管理平台：通过 Hub 服务器（PostgreSQL 后端、REST API、WebSocket 实时推送、连接器、告警、备份恢复）将 Proxmox、TrueNAS、Docker、Home Assistant 与主机指标聚合到一处，配套原生 GPUI 桌面客户端、CLI、跨平台 Agent 与 iOS 应用。所有连接使用 TLS 1.3 与后量子密钥交换，静态数据用 AES-256-GCM 加密。Hub 需要 Linux 主机上的 Docker 与 Compose 插件运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Hub 内置 MCP 服务器、连接器、告警与备份恢复
- 桌面客户端覆盖仪表盘、终端、文件、远程视图、审计日志等页面
- 提供 Linux/macOS/Windows 原生 Agent 与 CLI
- TLS 1.3 混合后量子密钥交换与 AES-256-GCM 静态加密

## 适用场景

- 在自托管环境中统一查看与管理 Proxmox、TrueNAS、Docker 设备
- 通过桌面端远程查看设备屏幕、访问终端与日志
- 接收 APNs 推送告警与 iOS 实时活动更新
- 用 CLI 在终端查询节点健康、拓扑、告警与审计事件

## 场景标签

 · 领域:基础设施/自托管运维

## 证据(README 行号)

> L5: **One self-hosted hub for every machine, VM and container in your homelab.**
> L13: LabTether brings Proxmox, TrueNAS, Docker, Home Assistant, and host metrics into
> L21:  WebSocket realtime feed, built-in MCP server, connectors, alerting, schedules,

## 星数曲线

```mermaid
xychart-beta
    title "labtether/labtether 星数(近 9 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-23"]
    y-axis "stars" 109 --> 121
    line [110, 114, 115, 117, 118, 119, 120, 119, 119]
```

2026-11-24 110 → 2026-12-23 119（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `d3718518bb46` · [字段定义](../../DATASET.md)*
