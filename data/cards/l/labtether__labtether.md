# labtether/labtether

⭐ 119 · Rust · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/labtether/labtether) · [官网](https://labtether.com) · 组织维护

**为 homelab 用户提供聚合多台机器/VM/容器监控的自托管中枢**

用 Rust 编写的自托管基础设施中枢：通过连接器把 Proxmox、TrueNAS、Docker、Home Assistant 与宿主机指标汇聚到一个 Hub，提供 REST API、WebSocket 实时推送、内置 MCP 服务器、告警、计划任务与备份恢复。配套原生 GPUI 桌面客户端、CLI、跨平台 agent 与 iOS 应用；所有连接使用 TLS 1.3 混合后量子密钥交换，静态数据用 AES-256-GCM 加密。Hub 经 Docker Compose 部署，依赖 PostgreSQL 19，要求 Compose 2.33.1 以上。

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

- 内置 MCP 服务器，Hub 提供连接器、告警、备份恢复
- Linux/macOS/Windows 原生 agent 经后量子加密 WSS 连接
- GPUI 桌面客户端覆盖设备、容器、终端、日志、审计等模块
- 附 CLI 与 iOS（SwiftUI + UniFFI 静态库）客户端

## 适用场景

- 在一个面板里集中查看 homelab 的节点、容器与服务状态
- 统一接收各机器的告警与审计事件
- 远程访问与管理家庭实验室中的 VM 与容器

## 场景标签

 · 领域:基础设施/运维监控

## 证据(README 行号)

> L5: **One self-hosted hub for every machine, VM and container in your homelab.**
> L23:  WebSocket realtime feed, built-in MCP server, connectors, alerting, schedules,

## 星数曲线

```mermaid
xychart-beta
    title "labtether/labtether 星数(近 9 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-22"]
    y-axis "stars" 109 --> 121
    line [110, 114, 115, 117, 118, 119, 120, 119, 119]
```

2026-11-23 110 → 2026-12-22 119（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `2582c6473f00` · [字段定义](../../DATASET.md)*
