# Lethe044/hermes-incident-commander

⭐ 76 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/Lethe044/hermes-incident-commander) · 个人维护

**自主检测、诊断并修复生产事故的 SRE 看门狗工具**

面向生产基础设施运维的独立 watchdog：按轮询采集 CPU/内存/磁盘指标及 HTTP/TCP/进程检查， breach 触发分诊、通知与可选的自动修复，并从本地 SQLite + 全文检索的事故库中复盘。分诊默认调用 Claude API；当 API key 缺失、网络错误或限流时回退到基于规则的诊断（此时不做自动修复）。提供 Prometheus 指标与 Grafana 面板、离线 HTML 仪表盘、静默时段/风暴限流、systemd 一键安装与 Kubernetes DaemonSet 部署。默认仅观察，重启/删除类操作需通过 allow-list 显式开启。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CPU/内存/磁盘 + HTTP/TCP/进程检查，只读探测（HTTP 仅 GET）
- Claude 分诊，API 不可用时回退规则诊断且不做自动修复
- Prometheus 指标、Grafana 面板与离线 HTML 仪表盘
- 事故风暴限流、静默时段、心跳 dead-man's switch 与 P0 升级重通知

## 适用场景

- 无人值守监控 Linux 主机的资源与关键服务并自动分诊告警
- 通过 PagerDuty/Slack/Teams/通用 webhook 按严重度路由通知
- 用本地事故库和周报 digest 做事后复盘与趋势分析
- 以 DaemonSet 形式每节点部署一个 watchdog

## 场景标签

 · 领域:DevOps/基础设施运维

## 证据(README 行号)

> L76: - 🛟 **Claude being unavailable no longer takes the watchdog down.** A
> L79:  rule-based diagnosis: the incident is still recorded, indexed and paged
> L198: - 🛰️ **Standalone Watchdog** - monitor a real host's CPU/memory/disk and failed

## 星数曲线

```mermaid
xychart-beta
    title "Lethe044/hermes-incident-commander 星数(近 6 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-21", "2026-11-23", "2026-12-04", "2026-12-07"]
    y-axis "stars" 71 --> 78
    line [72, 75, 76, 77, 76, 76]
```

2026-11-07 72 → 2026-12-07 76（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `9cafde23b0b7` · [字段定义](../../DATASET.md)*
