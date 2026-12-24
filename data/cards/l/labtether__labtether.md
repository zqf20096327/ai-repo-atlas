# labtether/labtether

⭐ 119 · Rust · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/labtether/labtether) · [官网](https://labtether.com) · 个人维护

**自托管 homelab 统一管理中枢，聚合 Proxmox/TrueNAS/Docker 等**

以 Rust 编写的自托管枢纽：将 Proxmox、TrueNAS、Docker、Home Assistant 与主机指标汇聚到同一界面，支持浏览器（WASM）与 GPUI 原生桌面客户端访问，另提供 CLI、跨平台 agent 与 iOS 配套应用。Hub 含 PostgreSQL 19 后端、REST API、WebSocket 实时流、内建 MCP server、连接器、告警、计划任务与备份恢复；所有连接使用 TLS 1.3 混合后量子密钥交换与 AES-256-GCM 静态加密。部署需一台带 Docker 与 Compose 插件的 Linux 机器。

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

- 内建 MCP server 与 REST API、WebSocket 实时流
- 桌面端（GPUI）、浏览器（WASM）、CLI、iOS 四种访问形态
- 跨平台 agent（Linux/macOS/Windows）经后量子 WSS 连接
- TLS 1.3 混合后量子密钥交换（X25519MLKEM768）与 AES-256-GCM 加密

## 适用场景

- 用一个界面管理 homelab 中所有机器、虚拟机与容器
- 自托管环境下集中查看日志、告警与设备拓扑
- 远程访问与终端操作内网服务

## 场景标签

 · 领域:基础设施管理/DevOps

## 证据(README 行号)

> L13: LabTether brings Proxmox, TrueNAS, Docker, Home Assistant, and host metrics into
> L21:  WebSocket realtime feed, built-in MCP server, connectors, alerting, schedules,

## 星数曲线

```mermaid
xychart-beta
    title "labtether/labtether 星数(近 8 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-24"]
    y-axis "stars" 113 --> 121
    line [114, 115, 117, 118, 119, 120, 119, 119]
```

2026-11-25 114 → 2026-12-24 119（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `7c51e5d93cfd` · [字段定义](../../DATASET.md)*
