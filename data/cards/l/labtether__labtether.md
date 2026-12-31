# labtether/labtether

⭐ 119 · Rust · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/labtether/labtether) · [官网](https://labtether.com) · 个人维护

**homelab 自托管中枢：统一管理机器/VM/容器监控**

用 Rust 编写的自托管基础设施中枢，将 Proxmox、TrueNAS、Docker 与主机指标汇聚到一个 Hub，通过浏览器、GPUI 原生桌面应用、CLI、iOS 伴侣应用访问，并提供跨平台 agent 采集数据与 Home Assistant 集成。Hub 后端为 SQLite（默认）或 PostgreSQL，提供 REST API、WebSocket 实时流、内置 MCP server、告警、备份恢复等。连接使用 TLS 1.3 与后量子密钥交换，静态数据用 AES-256-GCM 加密。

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

- 汇聚 Proxmox/TrueNAS/Docker 与主机指标到单一 Hub
- 浏览器（WebAssembly）、GPUI 桌面、CLI、iOS 多端访问
- 内置 MCP server、REST API 与 WebSocket 实时流
- TLS 1.3 后量子密钥交换与 AES-256-GCM 静态加密

## 适用场景

- 统一监控家里的 Proxmox、TrueNAS 和 Docker 主机
- 通过远程视图和终端管理多台设备
- 配置告警、计划任务与 webhook 通知

## 场景标签

 · 领域:运维/基础设施

## 证据(README 行号)

> L13: LabTether brings Proxmox, TrueNAS, Docker, and host metrics into one self-hosted
> L21:  PostgreSQL 19 backend, REST API, WebSocket realtime feed, built-in MCP

## 星数曲线

```mermaid
xychart-beta
    title "labtether/labtether 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-31"]
    y-axis "stars" 117 --> 121
    line [118, 119, 120, 119, 119]
```

2026-12-01 118 → 2026-12-31 119（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `c25f52c29bbd` · [字段定义](../../DATASET.md)*
