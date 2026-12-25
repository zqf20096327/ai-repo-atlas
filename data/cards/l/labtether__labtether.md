# labtether/labtether

⭐ 119 · Rust · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/labtether/labtether) · [官网](https://labtether.com) · 组织维护

**自托管 homelab 统一管理中枢：聚合 Proxmox/TrueNAS/Docker**

用 Rust 编写的自托管基础设施管理中枢，将 Proxmox、TrueNAS、Docker 与主机指标聚合到统一界面，支持浏览器（WebAssembly）与 GPUI 原生桌面端访问，附 CLI、跨平台 agent、iOS 伴侣应用与 Home Assistant 集成。Hub 端基于 PostgreSQL 19，提供 REST API、WebSocket 实时推送、内置 MCP server、告警与备份恢复。连接采用 TLS 1.3 混合后量子密钥交换，静态数据用 AES-256-GCM 加密。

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

- 统一聚合 Proxmox、TrueNAS、Docker 与主机指标
- 内置 MCP server，供 AI agent 访问基础设施
- 桌面（GPUI）、Web（WASM）、CLI、iOS 多端接入
- TLS 1.3 混合后量子密钥交换与 AES-256-GCM 静态加密

## 适用场景

- 在单一界面管理 homelab 中的虚拟机、NAS 与容器
- 通过 MCP 让 AI agent 查询和操作家庭基础设施
- 远程查看设备拓扑、日志并接收告警推送

## 场景标签

 · 领域:自托管基础设施/运维监控

## 证据(README 行号)

> L13: LabTether brings Proxmox, TrueNAS, Docker, and host metrics into one self-hosted
> L21:  WebSocket realtime feed, built-in MCP server, connectors, alerting, schedules,

## 星数曲线

```mermaid
xychart-beta
    title "labtether/labtether 星数(近 7 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-25"]
    y-axis "stars" 114 --> 121
    line [115, 117, 118, 119, 120, 119, 119]
```

2026-11-26 115 → 2026-12-25 119（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `89766c5c7547` · [字段定义](../../DATASET.md)*
