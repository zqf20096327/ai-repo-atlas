# Lethe044/hermes-incident-commander

⭐ 76 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/Lethe044/hermes-incident-commander) · [官网](https://lethe044.github.io/hermes-incident-commander/) · 个人维护

**自主 SRE 代理：检测、诊断并自愈生产事故**

构建于 NousResearch 的 Hermes Agent 之上的自主 SRE 代理，周期性轮询主机指标（CPU/内存/磁盘）与 HTTP/TCP/TLS/DNS/进程检查，生成事故诊断报告并支持自动修复；另提供独立 watchdog 模式，仅需 Anthropic API key 即可在 Linux 主机运行。带通知路由（Slack/Teams/PagerDuty/webhook）、安静时段与维护窗口、抖动检测、Prometheus 指标导出、Grafana 面板、离线仪表盘、SQLite 事故索引与定期摘要。提供 PyPI 包、Docker 镜像与 systemd 一键安装脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 检测→诊断→自愈的事故闭环，并提供事后学习机制
- 独立 watchdog 模式仅需 Anthropic API key，无需安装 Hermes
- 通知路由、安静时段、事故风暴限流与 P0 重提醒
- Prometheus 指标导出、Grafana 面板与离线事故仪表盘

## 适用场景

- 让代理自动值守生产主机并降低人工响应时间
- 为 Kubernetes 集群按节点部署 watchdog 做指标巡检
- 把 P0 事故路由到 PagerDuty、常规事故发到 Slack/Teams
- 定期生成事故趋势摘要用于周会复盘

## 场景标签

 · 领域:DevOps/运维自动化

## 证据(README 行号)

> L10: > **An autonomous SRE agent that detects, diagnoses, and heals production infrastructure - then learns from every i
> L14: watchdog** that runs on any real Linux host with nothing but an Anthropic API key -
> L49: - ☸️ **Kubernetes DaemonSet** - `deploy/kubernetes/`:

## 星数曲线

```mermaid
xychart-beta
    title "Lethe044/hermes-incident-commander 星数(近 5 点)"
    x-axis ["2026-11-13", "2026-11-21", "2026-11-23", "2026-12-04", "2026-12-12"]
    y-axis "stars" 74 --> 78
    line [75, 76, 77, 76, 76]
```

2026-11-13 75 → 2026-12-12 76（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `87aef5a9b7f3` · [字段定义](../../DATASET.md)*
